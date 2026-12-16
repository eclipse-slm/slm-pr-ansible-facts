# Execution environment of the legacy profile `ansible-facts-legacy` (profiler-legacy.json): like execution-environment/,
# but on the legacy base image ee-base 2.16-1 (ansible-core 2.16), whose modules run on targets with Python 2.7 and 3.6.
# Exactly the collections, roles and Python packages the playbooks of this repository use; the SLM ansible_service
# installs nothing at job start. Built and pushed by .github/workflows/build-execution-environment.yml.
ARG BASE_IMAGE=ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.16-1
FROM ${BASE_IMAGE}

USER root
COPY requirements.txt requirements.yml roles.yml /tmp/ee/
# An empty list (no entry below `collections:` / `roles:`) installs nothing.
RUN set -e; \
    if grep -qvE '^\s*(#|$)' /tmp/ee/requirements.txt; then \
        pip install --no-cache-dir -r /tmp/ee/requirements.txt; fi; \
    if grep -qE '^\s+- ' /tmp/ee/requirements.yml; then \
        ansible-galaxy collection install -r /tmp/ee/requirements.yml -p "$ANSIBLE_COLLECTIONS_PATH"; fi; \
    if grep -qE '^\s+- ' /tmp/ee/roles.yml; then \
        ansible-galaxy role install -r /tmp/ee/roles.yml -p "$ANSIBLE_ROLES_PATH"; fi; \
    chmod -R a+rX /usr/share/ansible; \
    rm -rf /tmp/ee /root/.ansible
USER 1000:0
