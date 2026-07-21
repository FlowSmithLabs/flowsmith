# Local Deployment

This directory will contain the Docker Compose configuration used to start the complete FlowSmith platform locally.

## Planned Services

- Workflow Definition Service
- Workflow Engine Service
- Task Dispatcher Service
- Demo Worker Service
- PostgreSQL
- Kafka
- Prometheus
- Grafana
- OpenTelemetry Collector

## Planned Command

```bash
docker compose -f deployment/docker-compose/docker-compose.yml up -d
```

The Compose configuration will be added after the initial component repositories provide runnable container images.
