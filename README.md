# Hi, I'm T-Py-T

I build platforms, homelabs and agent tooling in the open. Everything below
is public and meant to be cloned and tried. Each README explains how to run
it.

Three projects carry my current focus: agent and platform systems that are
comparable, bounded and easy to throw away.
[Highlander](https://github.com/T-Py-T/Highlander) compares coding-agent
harnesses on a frozen model and keeps a verifiable evidence bundle for every
trial, while [SwarmSpindle](https://github.com/T-Py-T/SwarmSpindle) runs a
local multi-agent workspace where agents claim files in writing and a spending
ceiling is checked before each request.
[trading-platform-orchestration](https://github.com/T-Py-T/trading-platform-orchestration)
is a tested Compose and Kubernetes contract that keeps probes, ports and
secrets aligned.

## Featured projects

- [Highlander](https://github.com/T-Py-T/Highlander): [Worked example](https://github.com/T-Py-T/Highlander#worked-example) · [Honest demo](https://github.com/T-Py-T/Highlander#honest-demo) · [Quickstart](https://github.com/T-Py-T/Highlander/blob/main/docs/QUICKSTART.md)
- [SwarmSpindle](https://github.com/T-Py-T/SwarmSpindle): [Honest demo](https://github.com/T-Py-T/SwarmSpindle#honest-demo) · [Getting started](https://github.com/T-Py-T/SwarmSpindle#getting-started) · [First-experiment guide](https://github.com/T-Py-T/SwarmSpindle/blob/main/docs/TRY_IT.md)
- [trading-platform-orchestration](https://github.com/T-Py-T/trading-platform-orchestration): [Worked example](https://github.com/T-Py-T/trading-platform-orchestration#worked-example) · [Honest demo](https://github.com/T-Py-T/trading-platform-orchestration#honest-demo) · [Local integration guide](https://github.com/T-Py-T/trading-platform-orchestration/blob/main/docs/QUICKSTART.md)

## Start here

A three-step tour of the featured projects. After the clone and the listed
prerequisites, each step runs on your own machine with no account, no cluster
and no paid model call.

1. **[Highlander](https://github.com/T-Py-T/Highlander)**
   - Time: `~3 min`
   - Prerequisites: Git and Python 3.11+, no package install.
   - Run: `doctor`, the deterministic `fake-t001.json` match and
     `verify-season` on the redacted GPT-5.4 bundle, from the
     [worked example](https://github.com/T-Py-T/Highlander#worked-example).
   - What it proves: frozen-model harness controls and self-checking trial
     evidence rebuild locally with zero paid model calls.
2. **[SwarmSpindle](https://github.com/T-Py-T/SwarmSpindle)**
   - Time: `~5 min`
   - Prerequisites: Git and Bun on macOS or Linux. Rootless Podman and a
     provider login are only needed for live sandboxed launches.
   - Run: `typecheck`, `build`, `bun test` and the unpaid
     `budget-probe.ts plan opus48` check, from the
     [honest demo](https://github.com/T-Py-T/SwarmSpindle#honest-demo).
   - What it proves: SQLite file-claim enforcement, the budget reservation
     made before each request and the stop-code views pass their tests
     before anything is spent.
3. **[trading-platform-orchestration](https://github.com/T-Py-T/trading-platform-orchestration)**
   - Time: `~2 min`
   - Prerequisites: Git and a Python 3.11+ virtualenv with
     `requirements.txt`. `kubectl` is optional, for dry-run overlay rendering.
     No cluster is required.
   - Run: `pytest tests/test_gitroll_manifests.py -v`, from the
     [worked example](https://github.com/T-Py-T/trading-platform-orchestration#worked-example).
   - What it proves: Compose and Kubernetes manifests share an enforced
     contract for TCP liveness versus degrading HTTP `/healthz` readiness
     probes, pinned image tags, unmounted service-account tokens and no
     committed secrets.

GitHub Actions badges on the linked repositories can show runs blocked by
account billing rather than test regressions. The local gate commands in each
repository's `README.md` remain the authoritative check.

**Want to browse instead?** Pick a shelf.

## Agents and evaluation

| Project | Try it if you want to… |
| --- | --- |
| [Highlander](https://github.com/T-Py-T/Highlander) | Compare AI coding-agent harnesses head to head, with the same models, tasks and evaluators. |
| [SwarmSpindle](https://github.com/T-Py-T/SwarmSpindle) | Watch and steer a swarm of Pi agents from one local workspace, with searchable conversations, shared artifacts and a spending cap. |

## Platforms and homelab

| Project | Try it if you want to… |
| --- | --- |
| [nix-homelab](https://github.com/T-Py-T/nix-homelab) | Turn on media, monitoring, Git, smart-home and local-AI services by listing NixOS profiles. |
| [kubernetes-gitops-homelab](https://github.com/T-Py-T/kubernetes-gitops-homelab) | Borrow a layered Argo CD design for multi-environment clusters, with private values kept out of the public repo. |
| [talos-cluster-testing](https://github.com/T-Py-T/talos-cluster-testing) | Run two Talos Linux nodes as containers from one Compose file. |
| [trading-platform-orchestration](https://github.com/T-Py-T/trading-platform-orchestration) | See how a componentized trading platform wires together with Compose, Kubernetes and manifest tests. |
| [chezmoi-dotfiles](https://github.com/T-Py-T/chezmoi-dotfiles) | Bootstrap a familiar shell, editor and toolchain on macOS, Linux, WSL, Fedora Atomic or a dev container. |

## Earlier case studies and game-agent labs

Older delivery pipelines and reinforcement-learning experiments. Expand a
shelf to see it.

<details>
<summary>Delivery case studies (3 repositories)</summary>

| Project | Try it if you want to… |
| --- | --- |
| [eks-jenkins-microservices-cicd](https://github.com/T-Py-T/eks-jenkins-microservices-cicd) | Walk a polyglot workload through Jenkins, Terraform, Trivy and EKS, with Prometheus and Grafana. |
| [aks-ado-microservices-cicd](https://github.com/T-Py-T/aks-ado-microservices-cicd) | Do the same on Azure: Azure DevOps pipelines, Trivy and environment promotion on AKS. |
| [Full-Jenkins-CICD-Java-WebApp](https://github.com/T-Py-T/Full-Jenkins-CICD-Java-WebApp) | Follow a Java app from Maven through Nexus, SonarQube, Trivy and Terraform to EKS. |

</details>

<details>
<summary>Reinforcement learning and game agents (4 repositories)</summary>

| Project | Try it if you want to… |
| --- | --- |
| [ants-strategy-agent](https://github.com/T-Py-T/ants-strategy-agent) | Play with a deterministic Ants agent: local engine, replay visualizer and benchmark harness. |
| [starcraft2-ppo-agent](https://github.com/T-Py-T/starcraft2-ppo-agent) | Train a Protoss StarCraft II agent with PPO, process-safe IPC and headless regression tests. |
| [Carla_RL](https://github.com/T-Py-T/Carla_RL) | Train a DQN in highway-env and serve the policy as a versioned TorchScript service. |
| [gta5-vision-driving-agent](https://github.com/T-Py-T/gta5-vision-driving-agent) | Dig into a legacy vision-driving experiment: screen capture, an imitation policy and CNN trials. |

</details>

## What I'm into

Local AI, agent tooling and swarms, where platform engineering meets ML. I like
building harnesses and runtimes that make agent systems comparable, bounded
and easy to throw away.

## Private labs

Omarchy ARM64 developer images, deeper Talos cluster experiments and further
Nix labs stay private for now. They aren't set up for public cloning yet.

## Contact

- GitHub profile: [`@T-Py-T`](https://github.com/T-Py-T)
- Bugs, questions or ideas about a project: open an issue on that repository.
- Feedback on this profile:
  [`T-Py-T/T-Py-T/issues`](https://github.com/T-Py-T/T-Py-T/issues)
- Security reports: use private vulnerability reporting as described in the
  affected repository's `SECURITY.md`, not a public issue.

## Housekeeping

This profile's license and security policy: [LICENSE](LICENSE) ·
[SECURITY.md](SECURITY.md). Each linked repository keeps its own.

<details>
<summary>Easter egg (animated GIF)</summary>

You came for the code; you got Rickrolled. [Open nice.gif](nice.gif) (animated, about 5.5 MB).

</details>
