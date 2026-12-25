# Kubernetes recipe

An Orca per-workspace environment recipe that runs each workspace as its own Orca server pod on a Kubernetes cluster. Orca runs the scripts on your desktop, pairs to the server the pod starts, and keeps the pod's disk across suspend and resume.

Per instance it creates a StatefulSet (one replica, one PVC), a Service and an OpenShift Route, all labelled `orca.vm/instance=<id>`. `destroy` deletes everything with that label, so a `create` that died half way is cleaned up too.

## Requirements

- `kubectl` and `jq` on the desktop, and access to the cluster and namespace.
- An OpenShift-style `Route` API (plain Kubernetes needs an Ingress or Gateway in place of the Route in `k8s-create.sh`).
- A container image with `orca-ide`, `git` and `openssh-client`. Its entrypoint must accept `server <orca-ide serve args>`.
- A wildcard domain that routes to the cluster, and TLS on it.

## Setup

1. Copy `orca.yaml` and `scripts/` into the repository you open in Orca. The recipe only shows up under **Run on** when `orca.yaml` is on the project's primary branch.
2. Copy `scripts/orca-vm/k8s.env.example` to `k8s.env` and fill it in, or export the same variables before starting Orca.
3. Check the wiring: `orca vm recipe doctor k8s --json`, then `orca vm recipe doctor k8s --provision --json` to create and destroy a pod end to end.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `K8S_CONTEXT` | current kubectl context | cluster to use |
| `K8S_NAMESPACE` | `orca` | namespace for the pods |
| `K8S_ROUTE_DOMAIN` | required | pods are exposed at `<name>.<domain>` |
| `ORCA_AGENT_IMAGE` | required | server image |
| `GH_TOKEN` / `GITHUB_TOKEN` | unset | passed to the cluster as a Secret to clone private repos over HTTPS |

Tokens are piped into a Secret and never written to a file or put in a command line.

## Notes

- The pairing link is a credential. Keep the Route on a network you trust.
- Each pod is a separate Orca server. Other devices pair to it with `orca-ide pair --address wss://<host>` run in the pod.
