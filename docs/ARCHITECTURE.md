# Architecture

## Overview

This Helm chart provides a complete observability stack for microservices deployments, combining:

- **Tracing** - Distributed tracing via OpenTelemetry
- **Metrics** - Prometheus-compatible metrics exposition
- **Logging** - Optional centralized logging via Filebeat/ELK

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Kubernetes Cluster                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌────────────────────────────────────────────────────────────────────┐    │
│   │                        Service Pods                                  │    │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │    │
│   │  │   Service   │  │   Service   │  │   Service   │                 │    │
│   │  │      A      │  │      B      │  │      C      │                 │    │
│   │  │  ┌───────┐  │  │  ┌───────┐  │  │  ┌───────┐  │                 │    │
│   │  │  │ App   │  │  │  │ App   │  │  │  │ App   │  │                 │    │
│   │  │  │ :8080 │  │  │  │ :8080 │  │  │  │ :8080 │  │                 │    │
│   │  │  └───┬───┘  │  │  └───┬───┘  │  │  └───┬───┘  │                 │    │
│   │  │      │:8090 │  │      │:8090 │  │      │:8090 │  ◄── Metrics    │    │
│   │  │      │OTLP  │  │      │OTLP  │  │      │OTLP  │  ◄── Traces     │    │
│   │  └──────┼──────┘  └──────┼──────┘  └──────┼──────┘                 │    │
│   └─────────┼────────────────┼────────────────┼────────────────────────┘    │
│             │                │                │                              │
│             └────────────────┼────────────────┘                              │
│                              │                                               │
│                              ▼                                               │
│            ┌─────────────────────────────────────┐                          │
│            │       OpenTelemetry Collector        │                          │
│            │                                      │                          │
│            │  ┌──────────┐  ┌──────────────────┐ │                          │
│            │  │ Receivers│  │   Processors     │ │                          │
│            │  │ - OTLP   │→ │ - batch          │ │                          │
│            │  │   :4317  │  │ - k8sattributes  │ │                          │
│            │  │   :4318  │  │ - resource       │ │                          │
│            │  └──────────┘  └────────┬─────────┘ │                          │
│            │                         │           │                          │
│            │                ┌────────▼────────┐  │                          │
│            │                │    Exporters    │  │                          │
│            │                │ - Elasticsearch │  │                          │
│            │                │ - Debug         │  │                          │
│            │                └─────────────────┘  │                          │
│            └──────────────────────┬──────────────┘                          │
│                                   │                                          │
└───────────────────────────────────┼──────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │       External Backend        │
                    │  (Elasticsearch / Jaeger)     │
                    └───────────────────────────────┘
```

## Data Flow

### Traces

1. Application instruments code with OpenTelemetry SDK
2. Traces sent to OTel Collector via OTLP (gRPC:4317 or HTTP:4318)
3. Collector enriches with K8s metadata (pod, namespace, deployment)
4. Traces exported to backend (Elasticsearch, Jaeger, etc.)

### Metrics

1. Application exposes Prometheus metrics on port 8090
2. Services annotated for Prometheus discovery
3. Prometheus scrapes metrics from service endpoints
4. Optionally, metrics sent via OTLP to collector

### Logs

1. Application writes structured logs (JSON via Serilog)
2. **Option A**: Logs sent directly via OTLP to collector
3. **Option B**: Filebeat sidecar ships logs to Elasticsearch

## Template Structure

```
templates/
├── _helpers.tpl        # Reusable template functions
├── deployment.yaml     # Service deployments (loop-based)
├── service.yaml        # Kubernetes services
├── configmap.yaml      # Application configuration
├── ingress.yaml        # External access
└── otel/
    ├── collector.yaml  # OTel Collector deployment
    ├── configmap.yaml  # Collector configuration
    └── rbac.yaml       # ServiceAccount & permissions
```

## Key Design Decisions

### Loop-Based Templating

Instead of separate templates per service, we use `range` to iterate over all services:

```yaml
{{- range $key, $service := .Values.services }}
{{- if $service.enabled }}
# Generate resources for each enabled service
{{- end }}
{{- end }}
```

**Benefits:**
- Add new services without modifying templates
- Consistent configuration across services
- Single source of truth

### No Operator Dependency

The OTel Collector deploys as a standard Deployment, not via the OpenTelemetry Operator:

**Benefits:**
- Works in any cluster (no CRDs required)
- Simpler RBAC (namespace-scoped)
- Easier troubleshooting

### ConfigMap-Based Configuration

Application settings injected via ConfigMaps:

```yaml
appsettings:
  Database:
    ConnectionString: "${DATABASE_URL}"
```

**Benefits:**
- Environment-specific configuration
- Secrets referenced via environment variables
- No image rebuilds for config changes

## Security Considerations

- Collector runs as non-root
- All capabilities dropped
- Secrets used for sensitive data (API keys, endpoints)
- RBAC limited to namespace scope
