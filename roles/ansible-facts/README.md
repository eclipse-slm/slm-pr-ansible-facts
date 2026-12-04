# Role ansible-facts

Converts the gathered Ansible facts of a host into an AAS submodel (`slm.aas.convert_to_sm`, runs on the controller)
and returns it with `set_stats` as `profiler_submodels.<resource_id>`. Needs gathered facts and the host variable
`resource_id`. See the [README](../../README.md) of the repository.

| Variable | Default | Meaning |
|---|---|---|
| `ansible_facts_submodel_id_short` | `AnsibleFacts` | idShort of the submodel; the id is `<idShort>-<resource_id>` |
| `ansible_facts_semantic_id` | Ansible facts documentation URL | Semantic id of the submodel |
| `ansible_facts_exclude_pattern` | virtual interfaces (`veth`, `docker`, `br-`, ...) | Facts and interfaces that are dropped |
