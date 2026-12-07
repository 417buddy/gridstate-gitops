# Project 4 — Argo CD KSOPS integration

## Purpose

Install KSOPS v4.5.1 in the Argo CD repo-server using its supported
installer command. Retain the Kustomize binary bundled with Argo CD.

## Required Argo CD configuration

- Kustomize build options: --enable-alpha-plugins --enable-exec
- Repo-server init container: viaductoss/ksops:v4.5.1
- KSOPS executable mounted at /usr/local/bin/ksops
- Age identity supplied through the Kubernetes Secret sops-age
- Secret key: keys.txt
- SOPS_AGE_KEY_FILE: /sops-age/keys.txt

## Secret contract

The Secret must exist in namespace argocd:

- Name: sops-age
- Type: Opaque
- Data key: keys.txt
- Value: the age private identity file

Never commit the age private identity or a plaintext copy to Git.
Do not create this Secret from a shell command that prints its contents.

## Patch files

- argocd-cm-patch.yaml: ConfigMap data patch
- repo-server-ksops-patch.yaml: strategic merge patch for repo-server

These are patch artifacts, not standalone replacements for the complete
Argo CD installation manifests.

## Security

Kustomize exec plugins execute repository-supplied programs in the
repo-server context. Only trusted repositories and contributors should
be allowed to use this Argo CD instance.

The age identity is mounted read-only. The repo-server must be able to
read the mounted file using its runtime security context.

## Deployment status

Prepared locally only. Not applied to a cluster.
The Argo CD version, KSOPS image availability, age Secret existence,
repo-server compatibility, and live manifest generation remain to be
verified before deployment.
