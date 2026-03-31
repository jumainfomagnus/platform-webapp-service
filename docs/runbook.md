# Runbook

<!-- TODO: Replace with your actual operational procedures. -->

## Service Information

| Field | Value |
|---|---|
| Service name | platform-webapp-service |
| Owning team | <!-- TODO --> |
| On-call rotation | <!-- TODO: Link to PagerDuty/Opsgenie --> |
| Dashboards | <!-- TODO: Link to Grafana/Datadog --> |
| Logs | <!-- TODO: Link to log aggregator --> |

## Common Procedures

### Restart the Service

```bash
# TODO: Add restart procedure
kubectl rollout restart deployment/platform-webapp-service -n production
```

### Scale the Service

```bash
# TODO: Add scaling procedure
kubectl scale deployment/platform-webapp-service --replicas=3 -n production
```

### Rollback a Deployment

```bash
# Using Helm
helm rollback platform-webapp-service 0 --namespace production --wait
```

## Incident Response

1. Check service health: `GET /health`
2. Review logs for errors
3. Check recent deployments
4. If caused by a deployment, execute rollback
5. Notify the owning team

## Escalation Path

1. On-call engineer
2. Team lead
3. Engineering manager
