# Tested environments

Only environments listed here have been verified. One live environment (kind) has been tested; see Results.

## Results

| Environment | Kubernetes version | Path (CPU/GPU) | Nodes / resources | Storage class | Date tested | Result | Notes |
|---|---|---|---|---|---|---|---|
| kind v0.30.0 on Docker Desktop 29.6.1 (arm64 host, VM 12 CPU / 8 GB) | v1.34.0 (`kindest/node:v1.34.0`) | CPU | 1 control-plane node | `standard` (rancher.io/local-path) | 2026-10-07 | pass | Fresh cluster `llm-lab`. Restart reused the cache (Ready in 7s, no model re-download). NetworkPolicy enforced: pod in `default` blocked, same-namespace pod allowed. The kind run was arm64; amd64 was first run on the Linode lab (next row). |
| Linode `us-ord`: 2-node K3s lab (`g6-standard-4` server + `g2-gpu-rtx4000a1-s` GPU worker, VPC) | v1.36.5+k3s1 on both nodes | GPU | server + 1x RTX 4000 Ada (20 GB), Ubuntu 24.04, kernel 6.8.0-134 | local-path | 2026-10-28 | pass with changes | All 11 GPU checks passed. Driver `nvidia-headless-580-server` 580.178.04, toolkit 1.20.1-1, device plugin chart 0.20.1, dcgm-exporter chart 4.8.4, model `llama3.2:3b` (3.1 GB, 100% GPU). Needed two fixes and a manual resume of the first `up` (see GPU section). Teardown (`gpu-session.sh down` + `verify`) was run afterwards and passed (see below); a real reaper deletion was not exercised. |
| Linode `us-ord`: 1-node K3s lab (`g6-standard-4`, 4 vCPU / 8 GB, VPC), the README's from-scratch path | v1.36.5+k3s1 | CPU | 1 server node, amd64, Ubuntu 24.04 | local-path | 2026-10-28 | pass | `check-prerequisites.sh`, `apply -k overlays/cpu`, `smoke-test.sh` all passed with `qwen2.5:0.5b`. First start (3.8 GB image pull plus 397 MB model) about 2.5 minutes. Pod used about 454m CPU and 621Mi memory; node memory 22%. Restart reached Ready in 7 s with no model or image re-download. NetworkPolicy enforced on K3s: a pod in `default` was blocked, a same-namespace pod reached the service. First amd64 run of this workload. |
| Linode `us-ord`: 1-node K3s lab rebuilt from scratch after `pulumi destroy` + `pulumi stack rm` (`g6-standard-4`, VPC), the README steps 1 to 3 run by hand | v1.36.5+k3s1 | CPU | 1 server node, Ubuntu 24.04 | local-path | 2026-12-02 | pass | `check-linode-token.sh`, `pulumi stack init` + `config set`, `pulumi up` (5 resources, 1m32s), `generate-inventory.sh`, `bootstrap.yml` (24 tasks, 0 failed), `validate.yml`, `check-prerequisites.sh`, `apply -k overlays/cpu` and `smoke-test.sh` all passed with `qwen2.5:0.5b` (bounded inference returned a response). Linode handed back the same public IP as the destroyed server; `.lab` host pins had been deleted by hand beforehand, so the stale-pin fix was not exercised. `stack rm` deleted the gitignored `Pulumi.<stack>.yaml`, so its config (`adminCidr`, `serverType`, `sshPublicKey`) had to be set again. Afterwards `playbooks/reaper.yml` was run on the rebuilt server with the dedicated reaper token (11 tasks, 0 failed): the dry run found 0 GPU session instances and the timer was enabled; it was not observed firing, and no real deletion was exercised. Not run this time: the restart and NetworkPolicy checks, any GPU session; startup time was not measured. Steps were run one by one, not as an unattended script. |
| Linode `us-ord`: the rebuilt 1-node lab plus a `g2-gpu-rtx4000a1-s` GPU worker (session `gpu1`, 1 h) | v1.36.5+k3s1 on both nodes | GPU | server + 1x RTX 4000 Ada, Ubuntu 24.04 | local-path | 2026-12-02 | pass with changes | All 11 GPU checks passed on the second validation run (`llama3.2:3b`, 100% GPU, driver 580.196.07). `up` stopped at the toolkit install (see the GPU rerun section); after the role fix the playbook, the overlay deploy and `validate-gpu.sh` were run by hand. Check 6 failed once (apparently because it ran before the container was up; not confirmed), then passed on rerun. Torn down afterwards (`gpu-session.sh down`, then `verify`: all four checks passed); the stale `llm-gpu-0` Node was left behind and deleted by hand (see the GPU rerun section). |
| Linode `us-ord`: the second rebuild of the 1-node lab plus a `g2-gpu-rtx4000a1-s` GPU worker (session `gpu2`, 1 h) | v1.36.5+k3s1 on both nodes | GPU | server + 1x RTX 4000 Ada, Ubuntu 24.04 | local-path | 2026-12-02 | pass with changes | `up` ran provisioning, the Ansible playbook (including the pinned toolkit install) and the overlay deploy without a manual resume, then failed its own validation stage on checks 3, 5 and 6 (a timing race, see the gpu2 section). Re-running `validate-gpu.sh` by hand a few minutes later passed 11/11 (`llama3.2:3b`, 100% GPU). The session record stayed `provisioned`, so this is not a clean unattended `up`. Torn down by the operator with `gpu-session.sh down` about 15 minutes after validation, 45 minutes before expiry; `verify` passed all four checks and the Node object was gone without a manual delete. |
| Linode `us-ord`: the third rebuild of the 1-node lab plus a `g2-gpu-rtx4000a1-s` GPU worker (session `gpu3`, 1 h) | v1.36.5+k3s1 on both nodes | GPU | server + 1x RTX 4000 Ada, Ubuntu 24.04 | local-path | 2026-12-03 | pass | `gpu-session.sh up` ran every stage on its own and the session reached `active`: no manual resume, no failed check. All 11 GPU checks passed on the first validation inside `up` (`llama3.2:3b`, 100% GPU). First `up` to reach ACTIVE; one run, not repeated. The session was left to expire: the reaper deleted the instance about 2.5 minutes after expiry (its first real deletion), and `down` then needed a manual `pulumi refresh` to finish because `pulumi destroy` fails on the already-deleted instance (see the gpu3 section). `verify` passed 4/4; the GPU namespace was still `Terminating` afterwards and cleared by itself later. |

**Result** values: `pass`, `pass with changes`, `fail`.

## Test checklist

For each environment, record whether these succeeded:

- [x] `./scripts/check-prerequisites.sh` (kind)
- [x] `kubectl apply -k manifests/overlays/<cpu|gpu>` (kind)
- [x] Model cache PVC bound (kind)
- [x] Pod Ready (startup and readiness probes pass) (kind)
- [x] Model-listing request returns expected output (kind)
- [x] Bounded inference request returns expected output (kind)
- [x] `./scripts/smoke-test.sh` (kind)
- [ ] `./scripts/cleanup.sh` (only the abort path has been exercised)

## Pinned versions

- Serving engine and image: `ollama/ollama:0.35.1`; resolved digest observed on arm64 kind: `sha256:292ee7945dfc3d5840a181f3ab86fedb1e66703e02c8af98b50f4da56b7e278c` (not pinned in the manifest)
- Model (CPU): `qwen2.5:0.5b`, Ollama model ID `a8b0c5157701`, 397 MB. The tag is mutable; this ID is observed, not enforced.
- Model (GPU): `llama3.2:3b`, Ollama model ID `a80c4f17acd5`, 3.1 GB, observed 100% on GPU.
- GPU stack: driver `nvidia-headless-580-server` 580.178.04, `nvidia-container-toolkit` 1.20.1-1, NVIDIA device plugin chart 0.20.1, dcgm-exporter chart 4.8.4.

## Static validation (no cluster or hosts)

| Date | Check | Result |
|---|---|---|
| 2026-10-07 | `shellcheck -x scripts/*.sh manifests/base/entrypoint.sh` | pass |
| 2026-10-07 | `yamllint manifests infra` | pass |
| 2026-10-07 | `kubectl kustomize manifests/overlays/{cpu,gpu}` | renders |
| 2026-10-07 | `ansible-lint`, `ansible-playbook --syntax-check` | pass |
| 2026-10-07 | `pulumi preview` (dummy token, local backend) | plans 2 resources, no errors |
| 2026-10-07 | K3s pin guard rejects anything but an exact `v1.36.x+k3sN` | pass (offline test) |
| 2026-10-07 | `check-prerequisites.sh` kubectl skew warning (simulated 1.34 client / 1.36 server) | pass |
| 2026-10-07 | `pulumi preview` with `gpuType`, plus non-GPU plan rejected | pass (dummy token) |
| 2026-10-07 | Ansible GPU role/add-on templates: lint, syntax-check, render | pass |
| 2026-10-07 | `validate-gpu.sh` on kind (no GPU): fails cleanly with a clear message | pass (mechanics only) |
| 2026-10-07 | `pulumi preview` base project (VPC, subnet, server, firewall) | pass (dummy token) |
| 2026-10-07 | `pulumi preview` GPU project against a stand-in base stack: only instance + firewall created | pass (dummy token) |
| 2026-10-07 | `gpu-session.sh` approval gating, failure report, teardown order, verify (stub CLIs + fake Linode API) | pass (no real cloud) |
| 2026-10-07 | `gpu-reaper.sh` selection rules and by-id deletion (fake Linode API) | pass (no real cloud) |
| 2026-10-07 | `gpu-session.sh plan` against Linode's real public pricing API | pass ($0.52/hr x 2 h = $1.04) |
| 2026-10-28 | Reaper role: ansible-lint, syntax-check, empty-token refusal; `up` refuses when the reaper timer is inactive (stubs) | pass (no real cloud, no systemd) |
| 2026-10-28 | Real `pulumi preview` + `pulumi up` of the base stack (VPC, subnet, g6-standard-4 server, firewall) in us-ord | pass; 5 resources, server running |
| 2026-10-28 | Base server inspected over SSH: VPC `eth1` auto-configured, distro kernel + headers present, key-only SSH | pass (read-only) |
| 2026-10-28 | Base bootstrap on the real server: K3s v1.36.5+k3s1 installed, `validate.yml` passes, lab kubeconfig works through the firewall (kubectl 1.34 vs server 1.36, skew warning only) | pass |
| 2026-10-28 | Found and fixed: flannel VXLAN bound to public eth0 instead of the VPC; fixed with `flannel-iface`, re-verified `flannel.1 local 10.0.0.10 dev eth1` | fixed |
| 2026-10-28 | Second base build on a real server (`pulumi up`, bootstrap, `validate.yml`): hostname `llm-lab-server` and K3s node name `llm-lab-server` (no more `localhost`), `/etc/hosts` entry, cloud-init `preserve_hostname`, managed prompt block, flannel on the VPC `eth1` from first boot | pass |
| 2026-10-28 | Reaper deployed to the real server via `playbooks/reaper.yml`: dry run proves token/API access, `systemd-analyze verify` clean, token file 0600 root-only and absent from units/journal, timer enabled, hardened service ran in execute mode (0 candidates, `Result=success`); `gpu-session.sh up`'s precondition (`is-active llm-gpu-reaper.timer`) passes | pass (no real deletion exercised) |
| 2026-10-28 | Third base build: the new server was handed the address of the destroyed GPU worker, so the bootstrap failed with a changed-host-key error. Confirmed IP reuse against Linode and Pulumi, dropped the stale pin, bootstrap and `validate.yml` then passed. `generate-inventory.sh` now ties pins to instance ids (tested with stand-in keys and on the live lab) | fixed |

## Baseline and what is still NOT validated

Baseline is Kubernetes 1.36 via K3s `v1.36.5+k3s1`. Validated: the CPU path on
kind (v1.34.0), the base lab and reaper install on a real server, the CPU
workload on that lab (2026-10-28, the README's from-scratch path), and a full GPU
session on two real nodes running the same K3s version.

Still not validated, so none of it is claimed:

- **A repeatable unattended `up`:** the first real run failed twice after
  provisioning and was resumed by hand; the third (`gpu2`) failed its validation
  stage on a race; the fourth (`gpu3`, 2026-12-03) ran to ACTIVE with no manual
  step (see below). That is one clean run. It has not been repeated, and the
  validation wait has been exercised on a fresh node only once.
- **Reaper deletion, beyond one instance:** one real deletion has run (`gpu3`,
  2026-12-03, see below). It has not been repeated. `down` needed a manual
  `pulumi refresh` to finish after it; the script now refreshes first, untested.
- GPUs, regions, plans and clusters other than the one above.

## GPU lab validation (two nodes, K3s v1.36.5+k3s1): PASSED 2026-10-28

Run with `./scripts/validate-gpu.sh` (the final stage of `gpu-session.sh up`) on a
real `g2-gpu-rtx4000a1-s` worker in `us-ord`. Output: `GPU VALIDATION PASSED`.

| Check | Result |
|---|---|
| 1 same K3s version and Ready on both nodes | PASS (v1.36.5+k3s1) |
| 2 `nvidia` RuntimeClass | PASS |
| 3 GPU allocatable on the GPU node | PASS (`nvidia.com/gpu=1`) |
| 4 device plugin running on the GPU node | PASS |
| 5 inference pod on the GPU node, 1 GPU allocated | PASS |
| 6 `nvidia-smi` inside the pod | PASS (RTX 4000 Ada) |
| 7 inference request | PASS |
| 8 model loaded on the GPU | PASS (`llama3.2:3b`, 100% GPU) |
| 9 cross-node networking | PASS (client on the server node reached the service on the GPU node) |
| 10 metrics-server (`kubectl top nodes`) | PASS |
| 11 dcgm-exporter GPU metrics | PASS (3150 MiB framebuffer used, util series present) |

Also observed on the GPU node: flannel on the VPC interface (`local 10.0.0.20
dev eth1`), hostname preserved across the driver reboot, join-token file 0600.

**Bugs this run found (both fixed in the repo):**

| Symptom | Cause | Fix |
|---|---|---|
| Bootstrap failed immediately: `'k3s_version' is undefined` | The session inventory lives in `.lab/sessions/<id>/`, outside `infra/ansible`, so Ansible never loaded `group_vars` | `generate-inventory.sh` links `group_vars` next to a session inventory |
| K3s agent install failed: "Defaulted k3s exec command to 'agent' because K3S_URL is defined, but K3S_TOKEN or K3S_TOKEN_FILE is not defined" | The install script only checks the environment, not `config.yaml`, for the token | Join token written to a root-only file; `K3S_TOKEN_FILE` set for the installer and `token-file` in the config |

Both were invisible to the stub-based tests, because the stubs replaced the real
playbook run. The first `up` was resumed by running the playbook, the overlay
deploy and `validate-gpu.sh` by hand with the exact commands the script uses.

## GPU rerun on the rebuilt lab: PASSED 2026-12-02 (after one more fix)

Session `gpu1`, `g2-gpu-rtx4000a1-s`, `us-ord`, started with `gpu-session.sh up`
from a real terminal. The reaper was installed first (see the rebuild row). The
base server was a fresh rebuild, so this is the second real GPU session, not a
continuation of the first.

**Bug found (fixed in the repo):**

| Symptom | Cause | Fix |
|---|---|---|
| `up` failed in `gpu_runtime`: `nvidia-container-toolkit : Depends: nvidia-container-toolkit-base (= 1.20.1-1) but 1.20.2-1 is to be installed` ("held broken packages") | The role pinned only `nvidia-container-toolkit`. The NVIDIA apt repo had since published 1.20.2-1, so apt chose the newest companion packages, which the exact-version dependency rejects | The role pins `libnvidia-container1`, `libnvidia-container-tools`, `nvidia-container-toolkit-base` and `nvidia-container-toolkit` to the same `nvidia_container_toolkit_version` |

This did not occur on 2026-10-28 because 1.20.2-1 did not exist yet. Any unpinned
dependency on a moving repo can do the same, so a later patch release could break
other pins too.

**Recovery, as run:** the session was left provisioned (the script does not
auto-destroy). After the fix, `gpu-session.yml` was re-run against
`.lab/sessions/gpu1/inventory.yml` and finished with 0 failures (GPU node joined,
K3s detected the NVIDIA runtime, `nvidia-smi` reported an RTX 4000 Ada on driver
580.196.07). The GPU overlay was then applied and `validate-gpu.sh` run with the
commands the script uses. `session.json` was not edited, so the session record
still read `provisioned`, not ACTIVE.

**Validation:** the first run passed 10 of 11. Check 6 (`nvidia-smi` in the pod)
failed with `container not found ("server")`, apparently because it ran before the
container was up (not confirmed; the pod then showed Running, 0 restarts, and
`nvidia-smi -L` worked). The
second run passed all 11 (`GPU VALIDATION PASSED`).

**Teardown:** the operator ran `gpu-session.sh down --session gpu1` from a real
terminal about 49 minutes after the node joined, a few minutes before the 1-hour
expiry, so the reaper was not the one that deleted it. The output of `down` was
not captured here. `gpu-session.sh verify --session gpu1`, run afterwards, passed
all four checks: instance returns 404, 0 objects under the session tag, stack
gone, base server still 200. The Node object `llm-gpu-0` was still in the
cluster as `NotReady` and was deleted by hand with `kubectl delete node`;
whether `down` was still running or had skipped that step was not established.
Afterwards the cluster had one node, no GPU namespace and only the CPU
workload's volume.

Still not validated: an unattended `up` from start to finish (this run was
resumed by hand again), why the Node object survived `down`, and a real reaper
deletion.

## GPU session `gpu2`: validation race found 2026-12-02

Second GPU session on the rebuilt lab (reaper reinstalled first), started with
`gpu-session.sh up` from a real terminal, with the toolkit pin fix already in the
repo.

**What worked without help:** provisioning, `gpu-session.yml` (the toolkit
install that failed on `gpu1` completed, the node joined and showed `Ready`) and
the GPU overlay deploy. This is the furthest `up` has got unattended.

**Bug found (fixed in the repo):**

| Symptom | Cause | Fix |
|---|---|---|
| `up` failed in its validate stage: check 3 `allocatable nvidia.com/gpu=''`, check 5 `inference pod on ''`, check 6 `pod ... does not have a host assigned`; checks 1, 2, 4, 7 to 11 passed | `validate-gpu.sh` ran seconds after the node joined, before the device plugin registered the GPU and before the pod was scheduled and ready. Checks 7 and 8 passed because the smoke test they call waits for the rollout itself | `validate-gpu.sh` waits (up to 5 minutes) for allocatable GPU on the node, then for the deployment rollout, before any check runs |

Checked afterwards: the node advertised `nvidia.com/gpu=1` and the pod was
`Running` on it with 0 restarts, about 2 minutes after the node joined. Running
`validate-gpu.sh` by hand then passed all 11 checks (`GPU VALIDATION PASSED`).
The same race very likely explains the one-off check-6 failure on `gpu1`.

**What this does not show:** the fix was tested only against an already-running
cluster (it passed in about 29 s). It has not been exercised on a node that has
just joined, which is the case it exists for. `up` stopped on the failed
validation, so the session record stayed `provisioned` and never reached ACTIVE.

**Teardown:** the operator ran `gpu-session.sh down --session gpu2` from a real
terminal. About 15 minutes after the validation rerun the session read
`destroyed`, the instance returned 404 and no `gpu-*` stack remained, 45 minutes
before the 1-hour expiry, so the reaper deleted nothing. The output of `down` was
not captured here. `verify` then passed all four checks: instance 404, 0 objects
under the session tag, stack gone, base server still 200. Linode held 0
instances tagged `llm-gpu-session`. The cluster was back to one node and the
`llm-gpu-0` Node object was already gone, with no manual `kubectl delete`; the
only volume left was the CPU workload's. On `gpu1` that Node survived when
checked; that was probably `down` still running, but it was not established.

## GPU session `gpu3`: first `up` to reach ACTIVE, 2026-12-03

Third GPU session on a rebuilt lab (reaper reinstalled first, CPU workload
deployed beforehand), started with `gpu-session.sh up` from a real terminal. The
repo already had the toolkit pin fix and the validation wait described above.

**Result:** `up` ran provisioning, the Ansible playbook, the overlay deploy and
validation and reported `GPU session gpu3 is ACTIVE and validated`. The session
record read `active` and named the node `llm-gpu-0`. All 11 checks passed in the
validation inside `up`, including checks 3, 5 and 6, which failed on `gpu2` the
same way before the wait existed. No step was resumed by hand. The operator
pasted only the tail of the output (deploy, validation, summary); the earlier
stages were not captured here.

Checked independently afterwards, about 4 minutes after the node joined: node
`llm-gpu-0` `Ready` on v1.36.5+k3s1, the inference pod `Running` with 0 restarts,
the instance returned 200, and the session read 48 minutes from expiry. `up` had
reached ACTIVE no later than about 11 minutes after the approval; the exact time
was not recorded.

**What this does and does not show:** it is the first run of the whole `up` path
with no manual step, and the first time the validation wait ran on a freshly
joined node, which is the case it exists for. It is one run on one account. The
wait is the only change to the validation since `gpu2`, so it is the likely
reason checks 3, 5 and 6 passed this time, but a single pass does not prove it
because the race is timing-dependent.

### Expiry: the first real reaper deletion

The operator did not tear the session down; it ran to its 1-hour expiry
(10:20:40 CET, 09:20:40 UTC). The reaper's journal on the control-plane server
(UTC) shows its 5-minute timer seeing the session at 09:12:03 ("expires in 8
min") and 09:17:42 ("expires in 2 min"), then at 09:23:05 `EXPIRED instance
<id> (<label>) session=gpu3 expired 2 min ago` and at 09:23:06 `deleted <id>
(verified: GET returns 404)`. That is about 2.5 minutes after expiry, within one
timer interval. The service runs `gpu-reaper.sh --execute`. The instance
returned 404 afterwards and no instance carried the session tag. It deleted only
the instance, as designed, and logged that Pulumi and Kubernetes state needed
reconciling with `gpu-session.sh down --session gpu3`.

### `down` after a reaper deletion

| Symptom | Cause | Status |
|---|---|---|
| `pulumi destroy` in `down` deleted the session firewall, then failed on the instance with `Error deleting Linode instance <id>: [404] Not found`, and `down` exited with "destroy failed; the instance may still be billing" | The reaper had already deleted the instance, but Pulumi state still listed it; destroy cannot delete a resource that is gone | Worked around by hand with `pulumi refresh --stack <session stack> --yes`, which dropped the missing instance from state only; the second `down` then ran to completion. Afterwards `down` was changed to run that refresh before `pulumi destroy` (a failed refresh only warns). **That change has not been run against a real reaper-deleted session**, so it is untested beyond a syntax check |
| `down` waited out its 180 s namespace-delete timeout on each run | The script deletes the namespace "while the node is still alive so the volume is cleaned"; after a reaper deletion the node is `NotReady`, so the pod stays `Terminating` | Expected in this case; the script warns and continues |

After the second `down`: the session read `destroyed`, the `llm-gpu-0` Node and
the Pulumi stack were gone, and `verify` passed all four checks (instance 404, 0
objects under the session tag, stack gone, base server 200). Not clean: the
`llm-inference-gpu` namespace was still `Terminating` about 145 minutes after its
deletion began, holding the pod (stuck `Terminating`, bound to the deleted
node), the `model-cache` PVC and its PV. None of that bills. When checked
again later, with no manual step taken, the pod, namespace, PVC and PV were all
gone and the cluster was back to one node and the CPU workload's volume. The
likely cause is Kubernetes garbage-collecting the orphaned pod once its Node
object had been deleted, but that was not confirmed, and the time it took was
not recorded (more than 2 hours). The output of the first `down` was seen only
as the pasted destroy error, and the first namespace result was not captured.

## GPU session teardown: PASSED 2026-10-28

`./scripts/gpu-session.sh down --session first` on the session above. Sequence as
run: delete namespace `llm-inference-gpu` (node still alive) → `pulumi destroy`
of the session stack (3 resources, 43 s; the instance itself 38 s) → delete the
stale Node object → remove the stack → `verify`. The script's `verify` passed all
four checks:

| Check | Result |
|---|---|
| GPU instance deleted | PASS (`GET` returns 404) |
| No tagged billable objects | PASS (tag listing: 0 objects) |
| Stack holds no resources | PASS (stack gone) |
| Base control plane intact | PASS (server still returns 200) |

Independent checks afterwards (direct API, kubectl, Pulumi): the session
firewall also returns 404; the account holds only its original resources plus the
lab's own server, VPC and base firewall; no new volumes; the cluster is back to one
node with no leftover PVs; the Pulumi GPU project has no stacks. Pods that were
bound to the deleted node showed as Running for under a minute, then were
garbage-collected. The idle GPU add-ons remain with 0 desired pods.

