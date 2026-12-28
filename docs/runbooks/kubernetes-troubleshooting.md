# CloudShield X — Kubernetes Troubleshooting

## Incident 01 — Application Images Unavailable

Problem: Application images were initially loaded into the incorrect Minikube profile.

Resolution: Loaded the required images into the devops profile and verified their availability.

Learning: Always verify Kubernetes context and Minikube profile before deployment.

## Incident 02 — Metrics API Not Available

Problem: kubectl top could not retrieve resource utilization.

Resolution: Enabled the Minikube Metrics Server addon and verified metrics availability.

Learning: Kubernetes resource metrics require a functioning metrics provider.

## Incident 03 — Website Displays No Products

Problem: Frontend and backend were running, but products were missing.

Root Cause: The Kubernetes MongoDB database used separate persistent storage and did not contain the Docker environment's sample data.

Resolution: Verified API connectivity and database collections, then initialized the empty database with sample data.

Learning: Infrastructure health does not guarantee application functionality.

## Experiment 04 — Backend Pod Failure

Action: Deleted the backend Pod.

Result: Kubernetes recreated the Pod in approximately 11 seconds.

## Experiment 05 — Frontend Pod Failure

Action: Deleted the frontend Pod.

Result: Kubernetes recreated the Pod in approximately 12 seconds.

## Experiment 06 — MongoDB Pod Failure

Action: Deleted the MongoDB StatefulSet Pod.

Result: MongoDB recovered with the same stable Pod name and retained persistent storage. Recorded product, user and order counts were preserved.

## Experiment 07 — Liveness Probe Failure

Action: Intentionally caused repeated liveness probe failures in an isolated test Pod.

Result: The container restarted. Repeated failures eventually produced CrashLoopBackOff.

Resolution: Removed the temporary test Pod after the experiment.

## Experiment 08 — Readiness Probe Failure

Action: Removed the readiness marker file from an isolated Nginx Pod.

Result: The Pod became unready without restarting. Normal Service traffic was blocked until readiness recovered.

## Final Application Recovery

All 17 application recovery checklist items were confirmed complete.

## Key Lessons

- Running does not necessarily mean Ready.
- Liveness and readiness probes have different purposes.
- Persistent storage is not a replacement for backups.
- Kubernetes controllers maintain desired workload state.
- Troubleshooting should follow a systematic, layer-by-layer approach.
- Local recovery measurements should not be presented as production reliability guarantees.