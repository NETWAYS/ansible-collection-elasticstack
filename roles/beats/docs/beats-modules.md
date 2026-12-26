# Beats modules

The role writes each entry of `beats_filebeat_modules`, `beats_metricbeat_modules` and `beats_auditbeat_modules` unchanged under `filebeat.modules`, `metricbeat.modules` or `auditbeat.modules` in the configuration file of the Beat. An entry takes the options that Elastic documents for the module of the entry. The Beats do not read the files under `modules.d`, so only the modules in the list run. A list of your own replaces the default of the variable. Values encrypted with Ansible Vault end up as plain text in the configuration file of the Beat, which only root can read.

## Filebeat

A Filebeat module consists of filesets, such as `access` and `error` of the nginx module. A module reads only the filesets listed in the entry of the module, and a listed fileset is on unless the fileset has `enabled: false`. Filebeat does not start while a module has no fileset enabled. The `var.` options of each fileset are on the page of the module in [Filebeat modules](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-modules).

```yaml
beats_filebeat_modules:
  - module: nginx
    access:
      enabled: true
      var.paths:
        - /var/log/nginx/access.log*
    error:
      enabled: true
```

The default is an empty list. With the elasticsearch output the role runs the Filebeat setup when the list is not empty, and the setup loads the ingest pipelines that parse the events of the modules.

Earlier versions of the role took module names, ran `filebeat modules enable` for each name and wrote the syslog fileset of the system module. As an entry in `beats_filebeat_modules`, the system module of earlier versions reads the same files.

```yaml
beats_filebeat_modules:
  - module: system
    syslog:
      enabled: true
      var.paths:
        - /var/log/syslog
        - /var/log/messages
```

Filesets that were enabled in the files under `/etc/filebeat/modules.d` go into the entry of the module.

## Metricbeat

The default is the system module configuration that Elastic ships with Metricbeat.

```yaml
beats_metricbeat_modules:
  - module: system
    period: 10s
    metricsets:
      - cpu
      - load
      - memory
      - network
      - process
      - process_summary
      - socket_summary
    process.include_top_n:
      by_cpu: 5
      by_memory: 5
  - module: system
    period: 1m
    metricsets:
      - filesystem
      - fsstat
    processors:
      - drop_event.when.regexp:
          system.filesystem.mount_point: '^/(sys|cgroup|proc|dev|etc|host|lib|snap)($|/)'
  - module: system
    period: 15m
    metricsets:
      - uptime
```

An entry lists the `metricsets` of the module, the `period` between two fetches and, for a service, the `hosts` to fetch from. [Metricbeat modules](https://www.elastic.co/docs/reference/beats/metricbeat/metricbeat-modules) lists the modules and the options of each module. To add a module and keep the system metrics, put the new entry after the system entries of the default.

```yaml
  - module: nginx
    metricsets:
      - stubstatus
    period: 10s
    hosts:
      - http://127.0.0.1
```

With `xpack.enabled: true` and without `metricsets`, the elasticsearch module collects the data that Stack Monitoring in Kibana shows. See the [elasticsearch module](https://www.elastic.co/docs/reference/beats/metricbeat/metricbeat-module-elasticsearch) and [Collecting monitoring data with Metricbeat](https://www.elastic.co/docs/deploy-manage/monitor/stack-monitoring/collecting-monitoring-data-with-metricbeat).

```yaml
  - module: elasticsearch
    xpack.enabled: true
    period: 10s
    hosts:
      - https://elasticsearch1.example.com:9200
    username: remote_monitoring_user
    password: secret
    ssl.certificate_authorities:
      - /etc/metricbeat/elasticsearch-ca.crt
```

With the default `scope: node` each Elasticsearch node needs a Metricbeat with the node in `hosts`. With `scope: cluster` a single Metricbeat reads the whole cluster through one endpoint, for example a load balancer.

The elasticsearch role generates the password of `remote_monitoring_user` on the first run and stores the password on the CA host in the file that `elasticstack_initial_passwords` points to, by default `/usr/share/elasticsearch/initial_passwords`.

Earlier versions of the role took module names and enabled the configuration that the package ships under `/etc/metricbeat/modules.d`. The files under `/etc/metricbeat/modules.d` are no longer read, and the content of the files goes into the list.

## Auditbeat

The default loads the audit rules from the files in `/etc/auditbeat/audit.rules.d`, watches the files under `/bin`, `/usr/bin`, `/sbin`, `/usr/sbin` and `/etc`, and collects host, login, package, process, socket and user data with the system module.

```yaml
beats_auditbeat_modules:
  - module: auditd
    audit_rule_files:
      - "${path.config}/audit.rules.d/*.conf"
  - module: file_integrity
    paths:
      - /bin
      - /usr/bin
      - /sbin
      - /usr/sbin
      - /etc
    recursive: true
  - module: system
    enabled: "{{ elasticstack_variant == 'elastic' }}"
    datasets:
      - package
    period: 2m
  - module: system
    enabled: "{{ elasticstack_variant == 'elastic' }}"
    datasets: "{{ ['host', 'login', 'process'] + (['socket'] if ansible_facts['architecture'] == 'x86_64' else []) + ['user'] }}"
    state.period: 12h
    user.detect_password_changes: true
    login.wtmp_file_pattern: /var/log/wtmp*
    login.btmp_file_pattern: /var/log/btmp*
```

The OSS build of Auditbeat has no system module and exits when the module is enabled, so the default enables the system module only with the elastic variant. The socket dataset exists only on x86_64. [Auditbeat modules](https://www.elastic.co/docs/reference/beats/auditbeat/auditbeat-modules) lists the modules and the options of each module.

Audit rules can also go straight into the entry of the auditd module.

```yaml
beats_auditbeat_modules:
  - module: auditd
    audit_rules: |
      -w /etc/passwd -p wa -k identity
      -a always,exit -F arch=b64 -S execve,execveat -k exec
```
