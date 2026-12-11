# Getting started

This page shows how to run the collection. For installation see the [README](../README.md#using-this-collection), for what the roles expect from your inventory see [Requirements](requirements.md).

## Inventory groups

The roles place services on hosts by inventory group name. The group names and their defaults are listed in [Requirements](requirements.md#inventory-group-names).

Hosts in these groups get the respective services. Restricting your plays to only the appropriate hosts does **not** work, because the roles read facts from hosts in other groups, for example to generate certificates.

Make sure every host that should be configured is part of your playbook, including hosts that only run Beats. The collection first gathers facts from all hosts and then uses facts such as host names and IP addresses to connect the tools to each other.

By default Beats, Kibana and Logstash reach the other hosts by their names from your inventory, so these names have to resolve on those hosts, through DNS or the hosts files. Without that, set `elasticstack_address_mode` to `ip`, described with the [elasticstack role](../roles/elasticstack/README.md). Unlike the variables in the example playbook below, it belongs into your inventory, for example `group_vars/all`; in the `vars` of a play it stops the run.

## Before the first run

Redis has to be running for the default setup, because the default Logstash pipeline uses it. The example playbook below gets it there with the `geerlingguy.redis` role, listed under external requirements in the [README](../README.md#external-requirements).

The default Beats configuration collects file system logs written by `rsyslog`, which is why the example playbook installs it. Without syslog you will not receive any messages with the default configuration. If you do not want that, change the configuration of the beats role.

OSS packages exist only for Logstash and the Beats. The `elasticsearch` and `kibana` roles stop with `elasticstack_variant: oss`. On hosts with `oss` the `repos` role adds the OSS repository instead of the Elastic one, and the `logstash` and `beats` roles install their packages from it.

## Variables

Every role has its own set of variables, documented in the role's README. In addition the collection-wide `elasticstack_*` variables apply to any role and are documented centrally with the [elasticstack role](../roles/elasticstack/README.md). Two common ones:

* `elasticstack_release`: major release version of the Elastic Stack to configure (default: `8`)
* `elasticstack_variant`: variant of the stack to install, `elastic` or `oss` (default: `elastic`)

For pinning a specific version and for upgrading, see [Versions and upgrades](upgrades.md).

## Example playbook

The execution order of the plays matters. There are comments in the playbook below: either fill them with the correct values, such as `remote_user`, or take them as a hint about commonly used options.

```yaml
---
- hosts: all
  # remote_user: my_username
  become: true
  collections:
    - netways.elasticstack
  vars:
    #  elasticstack_release: 8
  roles:
    - repos

- hosts: elasticsearch
  # remote_user: my_username
  become: true
  collections:
    - netways.elasticstack
  vars:
    elasticsearch_jna_workaround: true
    #  elasticstack_release: 8
  roles:
    - elasticsearch

- hosts: logstash
  # remote_user: my_username
  become: true
  collections:
    - netways.elasticstack
  vars:
    elasticstack_override_beats_tls: true
    #  elasticstack_release: 8
  roles:
    - geerlingguy.redis
    - logstash

- hosts: kibana
  # remote_user: my_username
  become: true
  collections:
    - netways.elasticstack
  vars:
    #  elasticstack_release: 8
  roles:
    - kibana

- hosts: all
  # remote_user: my_username
  become: true
  collections:
    - netways.elasticstack
  vars:
    elasticstack_override_beats_tls: true
    #  elasticstack_release: 8
  pre_tasks:
    - name: Install Rsyslog
      ansible.builtin.package:
        name: rsyslog
    - name: Start rsyslog
      ansible.builtin.service:
        name: rsyslog
        state: started
        enabled: true
  roles:
    - beats
```

The `collections` entry only makes the short role names resolvable. It is per play, which is why it appears in every one of them. Inside a role it has no effect, so keep using fully qualified module names such as `ansible.builtin.package` in your own tasks.

## Generated passwords

Passwords for the built-in users are generated on the CA host during the first run. They are printed while they are generated and stored in the file that `elasticstack_initial_passwords` points to, by default `/usr/share/elasticsearch/initial_passwords`.

Elasticsearch always runs with security. In a full stack, `elasticstack_security` (default `true`) also connects Logstash and the Beats with TLS and credentials. `elasticstack_override_beats_tls: true` turns this off for the Beats: Logstash takes their connections without TLS, the collection creates no Beats certificates, and the Beats reach Elasticsearch over http and Kibana without credentials. Elasticsearch keeps its security, so the Beats can then only send to Logstash.

## Seeing what the tasks do

`elasticstack_no_log` defaults to `true`, because some tasks could reveal passwords in production. Set it to `false` if you want to see the output of all tasks.
