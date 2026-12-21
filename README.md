# SLM Ansible Facts profiler (slm-pr-ansible-facts)

Profiler of [Eclipse SLM](https://github.com/eclipse-slm/slm): gathers the Ansible facts of a resource (operating
system, CPU, memory, disks, network interfaces, ...) and publishes them as AAS submodel `AnsibleFacts` in the asset
administration shell of the resource.

## Description

`run.yml` runs on every host of the inventory group `ssh` (no `become`, nothing is changed on the host):

1. gathers the facts (`gather_facts: true`),
2. drops the facts of virtual network interfaces (`veth*`, `docker*`, `br-*`, `cali*`, `flannel*`, `cni*`, `vxlan*`,
   ...; variable `ansible_facts_exclude_pattern` of the role `ansible-facts`),
3. converts the facts on the controller into an AAS submodel with `slm.aas.convert_to_sm` of
   [ansible-collection-aas](https://github.com/eclipse-slm/ansible-collection-aas) (AAS V3 JSON),
4. returns the submodel with `set_stats`.

| Action | Playbook | Connection | Parameters | Result |
|---|---|---|---|---|
| `RUN` | `run.yml` | `ssh` | none (host variable `resource_id`) | `set_stats`: `profiler_submodels: {"<resource_id>": [<submodel>]}` |

The submodel has the idShort `AnsibleFacts` and the id `AnsibleFacts-<resource_id>` (Resource Management only accepts
submodels whose id is `<idShort>-<resource_id>`). The playbook does not access Consul, Vault or the AAS servers.
The `valueType` of a property follows the Python type of the fact (`xs:boolean`, `xs:integer`, `xs:float`, otherwise
`xs:string`); with ansible-core 2.22 the fact `devices.<device>.sectors` is an integer (`xs:integer`, it was a string
with ansible-core 2.17).

The ansible_service of the SLM drops a job result (`artifactData`) larger than 1 MiB. A typical host produces 50 to
150 KB; every virtual interface adds about 2 KB, which is why they are dropped.

## Usage with Eclipse SLM

The profiler is defined by `profiler.json` in this repository. The SLM registers it at startup (initializer,
`init/profiler.json` with the repository URL and a tag); it can also be imported with
`POST /resource-management/resources/profiler/import-from-git` and the body
`{"repositoryUrl": "https://github.com/eclipse-slm/slm-pr-ansible-facts", "branch": "1.2.0"}`.
The SLM takes the git `ref` of the playbook from the imported tag and replaces `${profiler.version}` in the image name
with it, so the playbook of tag `1.2.0` runs in `ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts:1.2.0`.

When a profiler runs, Resource Management starts one job of the ansible_service per resource with a matching remote
access (`ssh`). The job's inventory contains the resource in the group `ssh` with the host variable `resource_id`;
Resource Management stores the returned submodel (create or replace) and references it from the AAS of the resource.

## Target runtime probe and execution environment per device

Two execution environments run the same playbook `run.yml` (`images` of the action in `profiler.json`):

| Image | Dockerfile | ansible-core | Targets (`requires.python`) |
|---|---|---|---|
| `ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts` | `execution-environment/` | 2.22 | Python >= 3.9 |
| `ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts-legacy` | `execution-environment-legacy/` (FROM `ee-base:2.16-1`) | 2.16 | Python 2.7 and 3.6 - 3.8 |

Which one runs for a device is decided by Resource Management from the submodel `TargetRuntime` of the resource, written
by the second profiler `target-runtime` (`profiler-probe.json`, playbook `probe.yml`, register it like `profiler.json`
with the file path `profiler-probe.json`). With `"runOn": ["REMOTE_ACCESS_ADDED"]` Resource Management starts the probe
by itself whenever a remote access is added to a resource, so it runs first on every new resource with an SSH access
(and on request: `POST /resources/{id}/target-runtime/probe`, or when a job needs the result). It only uses
`raw`, so it needs no Python on the target and runs in the default image: it lists the Python interpreters with their
versions (`python_interpreters`, `python_versions`), the operating system (`os_id`, `os_version_id`, `os_pretty_name`),
`architecture`, `init_system` and `systemd_version`.

`python-select.yml` (imported by `run.yml`) picks the Python of the target that the running ansible-core supports (2.16:
2.7 and 3.6 - 3.12, from 2.17: >= 3.9) and sets `ansible_python_interpreter`, because the default discovery takes
`/usr/bin/python3`, which is Python 3.4 / 3.5 on Raspbian 8 / 9. Python 3.4 and 3.5 do not work with any ansible-core:
such a host needs an installed `python2.7`.

## Usage without Eclipse SLM

The playbook is a plain Ansible playbook. Put the target hosts into the group `ssh` and give each a `resource_id`:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
          resource_id: 4a8c1f8e-0000-0000-0000-000000000001
```

Run it inside the execution environment image, which contains the collection and the Python packages:

```bash
docker run --rm -v "$PWD:/runner/project" -w /runner/project \
  -v ~/.ssh:/home/runner/.ssh:ro -e ANSIBLE_SHOW_CUSTOM_STATS=true \
  ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts:1.2.0 \
  ansible-playbook -i inventory.yml run.yml
```

Or install the collection (`ansible-galaxy collection install -r collections/requirements.yml`) and the Python
packages of `execution-environment/requirements.txt` locally. `ANSIBLE_SHOW_CUSTOM_STATS=true` prints the result.

## Execution environment

The playbook runs in its own execution environment image `ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts`, defined
in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages: `basyx-python-sdk`, `requests`), `requirements.yml` (collection `slm.aas`),
  `roles.yml` (no roles). Keep `requirements.yml` in sync with `collections/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-pr-ansible-facts:X.Y.Z`, the
branch `main` builds `:main`, pull requests only build. The legacy image is built the same way from
`execution-environment-legacy/` (second job of the workflow).

## Compatibility

| SLM version | profiler version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | executed by AWX |
| 1.4.0 | 1.1.0 | – | executed by AWX |
| 1.5.0 | 1.2.0 | 1.0 | executed by the `ansible_service`, result via `set_stats` |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `profiler.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
profilers at import.
