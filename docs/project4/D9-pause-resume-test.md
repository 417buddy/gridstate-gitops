# Project 4 — D9 Argo CD Pause and Resume Test

## Objective

Demonstrate that Argo CD automated self-healing can be paused and
resumed, using controlled Kubernetes Deployment replica drift.

## Target Application

- Application: gridstate-region-a
- Argo CD namespace: argocd
- Destination namespace: gridstate
- Git repository: https://github.com/417buddy/gridstate-gitops.git
- Git branch: project4-release
- Git path: k8s/project4-region-a
- Expected API replicas: 2
- Automated sync: enabled during the active test
- selfHeal: true
- prune: false

## Current Preparation State

The local Application manifest initially has:

- automated.enabled: false
- selfHeal: true
- prune: false

This is an intentional safe bootstrap state. Automated sync must
not be assumed enabled before the baseline is established.

The project4-release branch is currently local and must be made
available to Argo CD before live validation. No Git push is
authorized by this procedure.

Argo CD is not yet installed in Region A. KSOPS runtime integration
and secure age identity provisioning are also outstanding.

## Preconditions

1. Region A Kubernetes API is responsive and all nodes are Ready.
2. Argo CD is installed and its required components are healthy.
3. The Application source branch and path are reachable by Argo CD.
4. The Application has successfully rendered and decrypted its
   encrypted resources.
5. The Application is Synced and Healthy.
6. gridstate-api has exactly 2 available replicas.
7. The current Git revision and live Deployment state are recorded.
8. Existing evidence and workload state are preserved.
9. No unrelated reconciliation or cluster instability is present.

Do not execute during cluster instability.

## Phase 0 — Establish a Healthy Baseline

1. Apply the reviewed Application manifest with automated sync
   initially disabled.
2. Verify that the Application can render its source successfully.
3. Perform the initial controlled sync when separately authorized.
4. Confirm the Application is Synced and Healthy.
5. Confirm gridstate-api has 2 desired and 2 available replicas.
6. Record the Git revision and initial Application status.
7. Enable automated sync while retaining selfHeal=true and
   prune=false.
8. Wait for the Application to return to Synced and Healthy.

The pause/resume test must not begin until this baseline passes.

## Phase A — Pause Automated Sync

1. Capture the initial Application YAML and status.
2. Confirm automated.enabled=true and selfHeal=true.
3. Set automated.enabled=false.
4. Verify that the Application reports automated sync disabled.
5. Scale gridstate-api from 2 to 3 replicas.
6. Observe the Application and Deployment.
7. Confirm the Application reports OutOfSync.
8. Confirm the live Deployment remains at 3 replicas while paused.

Expected result: automated self-healing does not restore the
Deployment while automated sync is disabled.

## Phase B — Resume Automated Sync

1. Set automated.enabled=true.
2. Retain selfHeal=true and prune=false.
3. Observe Argo CD reconciliation.
4. Confirm the Deployment returns to 2 replicas.
5. Confirm 2 replicas are available.
6. Confirm the Application returns to Synced and Healthy.
7. Record the final Git revision, Application status, Deployment
   state, and timestamps.

Expected result: automated self-healing restores the Git-declared
replica count.

## Evidence to Capture

- Initial Application YAML and status.
- Initial Git revision.
- Initial Deployment replica count.
- Automated sync enabled before the pause.
- Pause operation and resulting Application status.
- Deployment remaining at 3 replicas while paused.
- Resume operation.
- Argo CD reconciliation evidence.
- Deployment restored to 2 replicas.
- Final Application status and timestamp.

## Safety and Cleanup

If the test does not reconcile successfully:

1. Restore gridstate-api to 2 replicas.
2. Ensure automated sync is enabled.
3. Verify the Application returns to Synced and Healthy.
4. Preserve failure evidence and investigate before retrying.

Do not delete resources, restart clusters, modify persistent data,
or change unrelated workloads as part of this test.

Do not enable pruning as part of this exercise.

## Acceptance Criteria

- Initial Application is Synced and Healthy.
- Automated sync is enabled before the pause.
- Pause is demonstrated with observable Deployment drift.
- Drift remains while automated sync is disabled.
- Resume is demonstrated with selfHeal enabled.
- Argo CD restores the Git-declared replica count.
- Final Application is Synced and Healthy.
- Evidence is captured for every phase.

Status: PENDING LIVE VALIDATION
