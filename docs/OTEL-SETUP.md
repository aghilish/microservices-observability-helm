# OpenTelemetry Setup Guide

## Overview

This chart includes a pre-configured OpenTelemetry Collector that receives telemetry from your applications and exports to various backends.

## Collector Architecture

```
Application Pods                    OTel Collector
┌──────────────────┐               ┌────────────────────────┐
│  Your App        │               │                        │
│  ┌────────────┐  │   OTLP/gRPC   │  Receivers             │
│  │ OTel SDK   │──┼───────────────▶  - otlp (4317/4318)   │
│  └────────────┘  │               │                        │
└──────────────────┘               │  Processors            │
                                   │  - batch               │
                                   │  - k8sattributes       │
                                   │  - resource            │
                                   │                        │
                                   │  Exporters             │
                                   │  - elasticsearch       │──▶ Backend
                                   │  - debug               │
                                   └────────────────────────┘
```

## Application Configuration

### .NET with OpenTelemetry

```csharp
// Program.cs
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter(options =>
        {
            options.Endpoint = new Uri(
                Environment.GetEnvironmentVariable("OTEL_EXPORTER_OTLP_ENDPOINT")
                ?? "http://otel-collector:4317"
            );
        }))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter());
```

### Node.js with OpenTelemetry

```javascript
const { NodeTracerProvider } = require('@opentelemetry/sdk-trace-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');

const provider = new NodeTracerProvider();
const exporter = new OTLPTraceExporter({
  url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://otel-collector:4317',
});

provider.addSpanProcessor(new BatchSpanProcessor(exporter));
provider.register();
```

### Python with OpenTelemetry

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

otlp_exporter = OTLPSpanExporter(
    endpoint=os.environ.get("OTEL_EXPORTER_OTLP_ENDPOINT", "otel-collector:4317"),
)
```

## Backend Configuration

### Elasticsearch

Create the credentials secret:

```bash
kubectl create secret generic otel-collector-credentials \
  --from-literal=es-endpoint="https://elasticsearch.example.com:443" \
  --from-literal=es-api-key="YOUR_API_KEY"
```

### Jaeger

To use Jaeger instead of Elasticsearch, provide a custom config:

```yaml
# values-jaeger.yaml
otelCollector:
  customConfig: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318

    processors:
      batch:
        timeout: 5s

    exporters:
      jaeger:
        endpoint: jaeger-collector.observability:14250
        tls:
          insecure: true

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [batch]
          exporters: [jaeger]
```

### Multiple Backends

Export to multiple backends simultaneously:

```yaml
otelCollector:
  customConfig: |
    exporters:
      elasticsearch:
        endpoint: ${env:ES_ENDPOINT}
        api_key: ${env:ES_API_KEY}
      jaeger:
        endpoint: jaeger-collector:14250

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [batch, k8sattributes]
          exporters: [elasticsearch, jaeger]
```

## Sampling Configuration

Configure sampling in your application settings:

```yaml
services:
  apiService:
    appsettings:
      OpenTelemetry:
        Sampler:
          # Sample all traces (development)
          Type: "AlwaysOn"

          # Sample 10% of traces (staging)
          # Type: "TraceIdRatioBased"
          # Ratio: 0.1

          # Sample 1% of traces (production)
          # Type: "TraceIdRatioBased"
          # Ratio: 0.01
```

## Kubernetes Attributes

The collector automatically enriches telemetry with Kubernetes metadata:

| Attribute | Description |
|-----------|-------------|
| `k8s.pod.name` | Pod name |
| `k8s.pod.uid` | Pod UID |
| `k8s.deployment.name` | Deployment name |
| `k8s.namespace.name` | Namespace |
| `k8s.container.name` | Container name |

## Troubleshooting

### Check Collector Logs

```bash
kubectl logs deployment/otel-collector -f
```

### Test OTLP Endpoint

```bash
# Port-forward the collector
kubectl port-forward svc/otel-collector 4317:4317

# Send a test span (requires otel-cli)
otel-cli span \
  --endpoint localhost:4317 \
  --service "test-service" \
  --name "test-span"
```

### Verify Traces in Backend

For Elasticsearch:
```bash
curl -X GET "elasticsearch:9200/traces-*/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size": 1}'
```

### Debug Mode

Enable detailed logging in the collector:

```yaml
otelCollector:
  customConfig: |
    exporters:
      debug:
        verbosity: detailed  # Show all telemetry data
```
