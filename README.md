# DefectDojo

This chart installs DefectDojo Community with its own CloudNativePG database,
Redis queue, persistent media storage, and a Traefik route.

The upstream DefectDojo chart is pinned to `1.9.74` (application `3.5.400`).
The wrapper uses the organization CNPG and Redis charts. It does not fork
upstream application templates.

## Dev deployment

Jenkins runs `clusterConfigurablePipeline()`, validates and scans the chart,
publishes it to GHCR, then installs branch and pull request builds into the
`defectdojo` namespace on the dev cluster. `charts/overrides.yaml` supplies the
dev settings. Main builds do not run Helm install.

The web UI is at https://dojo.dev.raulstechtips.dev.

Before the first build, the namespace must exist and contain the
`dev-raulstechtips-tls` wildcard certificate Secret. The cluster must provide
CloudNativePG, Traefik, and the Longhorn storage class
`longhorn-storage-class-replicas-1`.

The dev overrides use one database instance, disable database snapshot backups,
and allow CNPG to manage its own server certificate. Database connections still
require TLS. The application media PVC uses ReadWriteMany.

The upstream pre-install hook generates the application Secret `defectdojo`.
It contains the initial admin password and encryption keys. The Redis dependency
generates `defectdojo-redis-credentials` and preserves it on Helm upgrades.
CNPG generates `defectdojo-cnpg-cluster-app`. Do not delete these Secrets or
replace their values during an upgrade.

Retrieve the initial admin password from the `DD_ADMIN_PASSWORD` key of the
`defectdojo` Secret through your approved secret access workflow. The username
is `admin`. Never commit secret values or include them in build logs.

## Production profile

`activeProfile` defaults to `prod`. `global.activeProfile` takes precedence and
also sets the CNPG dependency profile. Dev overrides explicitly set it to `dev`.

Production renders application NetworkPolicies that allow DNS, the application
database, and Redis. Only selected Traefik pods can reach Django on port 8080.
Outbound third-party integrations are not enabled by these policies.

Production rendering rejects disabled application security contexts, root
containers, privilege escalation, added capabilities, unconfined seccomp, and
mounted application service account tokens. Upstream application containers
retain a writable root filesystem because their startup scripts write files;
the chart does not claim to enforce a read-only root filesystem.

Before a production install, supply the application and Redis Secrets, configure
the host and route, and satisfy the CNPG certificate, storage, and backup
prerequisites. This PR installs dev only. Cluster admission enforcement is
configured separately from this chart.

## Checks

```sh
helm dependency build charts
helm lint charts
helm lint charts -f charts/overrides.yaml
helm unittest charts
```

Do not save raw rendered manifests: dependency charts can generate Secret data.
Inspect resource summaries or remove Secret data before saving evidence.
