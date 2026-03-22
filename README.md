# Microservices Observability Helm Chart

A production-ready Helm chart for deploying multiple microservices to Kubernetes with built-in observability.

## Features

- **Multi-Service Deployment** - Deploy multiple services from a single values file using loop-based templating
- **OpenTelemetry Collector** - Built-in OTel Collector for traces, metrics, and logs
- **Prometheus Integration** - Automatic metrics annotations for service discovery
- **Filebeat Sidecars** - Optional log shipping to ELK stack
- **Multi-Environment Support** - Overlay values for local, staging, and production
- **Health Checks** - Configurable liveness and readiness probes
- **Ingress Support** - Optional external access with TLS

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster                           │
├─────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ api-service  │  │worker-service│  │    redis     │               │
│  │   Pod        │  │    Pod       │  │    Pod       │               │
│  │  ┌────────┐  │  │  ┌────────┐  │  │              │               │
│  │  │  App   │  │  │  │  App   │  │  │              │               │
│  │  └───┬────┘  │  │  └───┬────┘  │  │              │               │
│  │      │OTLP   │  │      │OTLP   │  │              │               │
│  └──────┼───────┘  └──────┼───────┘  └──────────────┘               │
│         │                 │                                          │
│         └────────┬────────┘                                          │
│                  ▼                                                   │
│         ┌───────────────────┐                                        │
│         │  OTel Collector   │                                        │
│         │  (traces/metrics/ │──────► Elasticsearch / Jaeger / etc.  │
│         │   logs)           │                                        │
│         └───────────────────┘                                        │
│                                                                      │
│         ┌───────────────────┐                                        │
│         │    Prometheus     │◄──── Service Discovery (annotations)   │
│         └───────────────────┘                                        │
└─────────────────────────────────────────────────────────────────────┘
```

## Quick Start

### Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- kubectl configured to your cluster

### Installation

```bash
# Add your container registry credentials (if using private registry)
kubectl create secret docker-registry registry-credentials \
  --docker-server=registry.example.com \
  --docker-username=YOUR_USERNAME \
  --docker-password=YOUR_PASSWORD

# Create OTel Collector credentials (optional, for Elasticsearch export)
kubectl create secret generic otel-collector-credentials \
  --from-literal=es-endpoint="https://elasticsearch.example.com:443" \
  --from-literal=es-api-key="YOUR_API_KEY"

# Install the chart
helm install myapp . -f values.yaml

# Or with environment overlay
helm install myapp . -f values.yaml -f values.production.yaml
```

### Local Development

```bash
# Use local values for development
helm install myapp . -f values.yaml -f values.local.yaml --namespace local

# Port-forward to access services
kubectl port-forward svc/api-service 8080:8080
```

## Configuration

### Adding a New Service

Add a new entry under `services` in your values file:

```yaml
services:
  myNewService:
    name: my-new-service
    enabled: true
    repository: registry.example.com/myapp/my-new-service
    tag: "1.0.0"
    replicas: 2
    port: 8080
    hasRoute: true      # Enable ingress
    hasConfigMap: true  # Generate ConfigMap from appsettings

    healthCheck:
      enabled: true
      path: /health
      initialDelaySeconds: 10

    appsettings:
      Serilog:
        MinimumLevel:
          Default: "Information"
      MyCustomSetting: "value"
```

### Key Configuration Options

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.namespace` | Target namespace | `default` |
| `global.environment` | Environment name | `development` |
| `prometheus.enabled` | Enable Prometheus annotations | `true` |
| `otelCollector.enabled` | Deploy OpenTelemetry Collector | `true` |
| `filebeat.enabled` | Enable Filebeat sidecars | `false` |
| `ingress.enabled` | Enable Ingress resources | `false` |

### OpenTelemetry Configuration

The chart deploys an OpenTelemetry Collector that:

1. Receives OTLP data (gRPC on 4317, HTTP on 4318)
2. Enriches with Kubernetes metadata (pod name, namespace, etc.)
3. Exports to configured backend (Elasticsearch by default)

To use a different backend, provide a custom collector config:

```yaml
otelCollector:
  enabled: true
  customConfig: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
    exporters:
      jaeger:
        endpoint: jaeger-collector:14250
    service:
      pipelines:
        traces:
          receivers: [otlp]
          exporters: [jaeger]
```

## Multi-Environment Setup

Create overlay files for each environment:

```bash
├── values.yaml           # Base configuration
├── values.local.yaml     # Local development
├── values.staging.yaml   # Staging environment
└── values.production.yaml # Production
```

Deploy with overlays:

```bash
# Staging
helm upgrade --install myapp . \
  -f values.yaml \
  -f values.staging.yaml \
  --namespace staging

# Production
helm upgrade --install myapp . \
  -f values.yaml \
  -f values.production.yaml \
  --namespace production
```

## Monitoring

### Prometheus Metrics

Services expose metrics on port 8090 by default. Prometheus discovers them via annotations:

```yaml
prometheus.io/scrape: "true"
prometheus.io/port: "8090"
prometheus.io/path: "/metrics"
```

### Distributed Tracing

All services send traces to the OTel Collector via OTLP. Configure sampling in appsettings:

```yaml
appsettings:
  OpenTelemetry:
    Sampler:
      Type: "TraceIdRatioBased"
      Ratio: 0.1  # Sample 10% of traces
```

## Troubleshooting

### Check Service Logs

```bash
kubectl logs deployment/api-service -f
```

### Check OTel Collector Logs

```bash
kubectl logs deployment/otel-collector -f
```

### Verify Metrics Endpoint

```bash
kubectl port-forward svc/api-service 8090:8090
curl localhost:8090/metrics
```

## License

MIT License - See [LICENSE](LICENSE) for details.
