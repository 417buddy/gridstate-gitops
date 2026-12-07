# Project 4 — D5 Kubernetes API Audit Logging

## Target
Enable Kubernetes API server audit logging on Region A.

## Existing environment
- K3d: v5.9.0
- K3s image: rancher/k3s:v1.35.5-k3s1
- Topology: 1 server, 2 agents
- API host: host.docker.internal
- API host port: 56027
- Existing server data and /var/log are persistent Docker volumes.

## Configuration
- Policy: k8s/region-a/audit-policy.yaml
- K3d fragment: k8s/region-a/audit-config-fragment.yaml
- Policy destination: /var/lib/rancher/k3s/server/audit-policy.yaml
- Audit log: /var/lib/rancher/k3s/server/logs/audit.log
- Log retention: 7 days
- Log rotation: 5 backups, 100 MB each

## Deployment requirements
1. Confirm Region A control-plane and datastore stability.
2. Back up the cluster state using a consistent, verified procedure.
3. Create the audit log directory with restrictive permissions:
   mkdir -p /var/lib/rancher/k3s/server/logs
   chmod 700 /var/lib/rancher/k3s/server/logs
4. Deploy the policy file.
5. Configure the K3s server startup arguments.
6. Perform a controlled restart during an approved maintenance window.
7. Confirm the API server starts with the audit arguments.
8. Generate a controlled API event.
9. Confirm the corresponding JSON audit event appears in audit.log.
10. Verify the event has the expected user, verb, resource, and response status.

## Safety boundary
The K3d fragment is not a complete cluster configuration and must not
be used alone with `k3d cluster create`.

No live cluster restart, recreation, token rotation, or workload deletion
is authorised by this preparation.

## Acceptance
D5 is PASS only after live API audit events are captured and verified.
