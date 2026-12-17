# Ansible Role: Beats

Installs and configures the Elastic [Beats](https://www.elastic.co/beats) on Linux systems: Filebeat, Auditbeat and Metricbeat. The role can run standalone or together with the other Elastic Stack roles. Beats can ship to Logstash or directly to Elasticsearch.

## Requirements

* The `community.crypto` collection (used to check certificate expiration).
* The Elastic repositories configured: use the [`repos`](../repos/README.md) role or provide them yourself.
* Without a full stack setup: for Beats that ship to Logstash, the CA, a client certificate and its key on the Beats hosts, at the paths in `beats_tls_cacert`, `beats_tls_cert` and `beats_tls_key`. Without a client certificate (`beats_tls_cert: ""`) only the CA is needed. `beats_logstash_tls: false` for a Logstash without TLS. For Beats that ship to Elasticsearch, `beats_elasticsearch_api_key`, or `beats_elasticsearch_username` and `beats_elasticsearch_password`.

## Example

```yaml
- name: Install Beats
  hosts: beats
  collections:
    - netways.elasticstack
  roles:
    - repos
    - beats
```

## Filebeat inputs

Filebeat can read from several sources (log files, syslog, journald, Docker, modules). For the structure of `beats_filebeat_log_inputs`, `beats_filebeat_journald_inputs` and the other input variables, see the [Filebeat inputs documentation](docs/filebeat-inputs.md).

## Tags

Run only parts of the role with `--tags`:

* `configuration` (alias `beats_configuration`): (re)write the Filebeat, Auditbeat and Metricbeat configuration without installing. Use `beats_filebeat_configuration`, `beats_auditbeat_configuration` or `beats_metricbeat_configuration` to limit it to one of them.
* `certificates`: only generate and distribute the TLS certificates.
* `renew_beats_cert` / `renew_ca`: force renewal of the Beats certificate.

The certificate tags only act in a full stack setup, where the collection creates the certificates from its own CA. `renew_ca` also needs the elasticsearch role in the same run, which renews the CA.

<!-- ANSIBLE DOCSMITH MAIN START -->
## Role variables<a id="variables"></a>

| Variable | Description |
|----------|-------------|
| `beats_filebeat`<br>**Type**: `bool`<br>**Default**: `true` | Install and manage Filebeat. |
| `beats_auditbeat`<br>**Type**: `bool`<br>**Default**: `false` | Install and manage Auditbeat. |
| `beats_metricbeat`<br>**Type**: `bool`<br>**Default**: `false` | Install and manage Metricbeat. |
| `beats_elasticsearch_hosts`<br>**Type**: `list` of `str` | Elasticsearch hosts the Beats ship to. When elasticstack_full_stack is true and this variable is not set, the role fills it with the addresses of the hosts in the inventory group named in elasticstack_elasticsearch_group_name, picked by elasticstack_address_mode and elasticstack_node_address. When elasticstack_full_stack is false, set it yourself as soon as a Beat uses the elasticsearch output, otherwise the run stops. |
| `beats_logstash_hosts`<br>**Type**: `list` of `str` | Logstash hosts the Beats ship to. When elasticstack_full_stack is true and this variable is not set, the role fills it with the addresses of the hosts in the inventory group named in elasticstack_logstash_group_name, picked by elasticstack_address_mode and elasticstack_node_address. When elasticstack_full_stack is false, set it yourself as soon as a Beat uses the logstash output, otherwise the run stops. |
| `beats_fields`<br>**Type**: `list` of `str` | Global fields added to the log and syslog (tcp/udp) inputs (not to the mysql, journald or docker inputs), given as a list of "key: value" strings. This is the global counterpart to the per-input fields. Unset by default. See the Filebeat inputs documentation. |
| `beats_logging`<br>**Type**: `str`<br>**Default**: `"file"` | Where the Beats log. Set to "file" to log into beats_logpath; any other value leaves the Beats built-in logging. |
| `beats_loglevel`<br>**Type**: `str`<br>**Default**: `"info"` | Log level for all Beats. |
| `beats_logpath`<br>**Type**: `str`<br>**Default**: `"/var/log/beats"` | Directory for the log files when beats_logging is "file". |
| `beats_filebeat_enable`<br>**Type**: `bool`<br>**Default**: `true` | Start and enable the Filebeat service. |
| `beats_filebeat_output`<br>**Type**: `str`<br>**Default**: `"logstash"`<br>**Choices**: `logstash`, `elasticsearch` | Where Filebeat sends its events. With "logstash" they pass through the Logstash pipelines and can be filtered and enriched there, which is what log lines usually need. With "elasticsearch" they go straight into the cluster. |
| `beats_filebeat_elastic_monitoring`<br>**Type**: `bool`<br>**Default**: `false` | Report Filebeat monitoring data through the Elastic Stack monitoring features. |
| `beats_filebeat_loadbalance`<br>**Type**: `bool`<br>**Default**: `true` | Enable load balancing for the Filebeat Logstash output. |
| `beats_filebeat_log_input`<br>**Type**: `bool`<br>**Default**: `true` | Read log files with the inputs from beats_filebeat_log_inputs. |
| `beats_filebeat_log_inputs`<br>**Type**: `dict`<br>**Default**: `{'messages': {'paths': ['/var/log/messages', '/var/log/syslog']}}` | Log files to read, keyed by a free name that becomes the filestream id. Each entry has paths and optional fields and multiline settings. See the Filebeat inputs documentation. |
| `beats_filebeat_take_over`<br>**Type**: `bool`<br>**Default**: `false` | Set take_over on the filestream inputs from beats_filebeat_log_inputs and on the MySQL slow log input, so they continue at the read positions of the log inputs that older versions of this role generated instead of reading the files again. Only needed once when upgrading hosts that still have log inputs. See the Filebeat inputs documentation. |
| `beats_filebeat_syslog_tcp`<br>**Type**: `bool`<br>**Default**: `false` | Enable a TCP syslog input. |
| `beats_filebeat_syslog_tcp_port`<br>**Type**: `int`<br>**Default**: `514` | Port of the TCP syslog input. |
| `beats_filebeat_syslog_udp`<br>**Type**: `bool`<br>**Default**: `false` | Enable a UDP syslog input. |
| `beats_filebeat_syslog_udp_port`<br>**Type**: `int`<br>**Default**: `514` | Port of the UDP syslog input. |
| `beats_filebeat_journald`<br>**Type**: `bool`<br>**Default**: `false` | Collect logs from journald. |
| `beats_filebeat_journald_inputs`<br>**Type**: `dict`<br>**Default**: `{'everything': {'id': 'everything'}}` | Journald inputs, keyed by a free name. Each entry has an id and optional include_matches filters. See the Filebeat inputs documentation. |
| `beats_filebeat_mysql_slowlog_input`<br>**Type**: `bool`<br>**Default**: `false` | Collect the MySQL/MariaDB slow query log, including multiline handling. |
| `beats_filebeat_modules`<br>**Type**: `list` of `str` | List of Filebeat modules to enable (experimental). Unset by default. |
| `beats_auditbeat_enable`<br>**Type**: `bool`<br>**Default**: `true` | Start and enable the Auditbeat service. |
| `beats_auditbeat_output`<br>**Type**: `str`<br>**Default**: `"elasticsearch"`<br>**Choices**: `logstash`, `elasticsearch` | Where Auditbeat sends its events. Defaults to "elasticsearch" because audit events already arrive structured and gain nothing from passing through Logstash. Set it to "logstash" to route them through the pipelines anyway. |
| `beats_auditbeat_setup`<br>**Type**: `bool`<br>**Default**: `true` | Run the Auditbeat setup (index management, ingest pipelines and Kibana dashboards). Only effective with the elasticsearch output; loading the dashboards additionally requires Kibana to be reachable. |
| `beats_auditbeat_loadbalance`<br>**Type**: `bool`<br>**Default**: `true` | Enable load balancing for the Auditbeat Logstash output. |
| `beats_metricbeat_enable`<br>**Type**: `bool`<br>**Default**: `true` | Start and enable the Metricbeat service. |
| `beats_metricbeat_output`<br>**Type**: `str`<br>**Default**: `"elasticsearch"`<br>**Choices**: `logstash`, `elasticsearch` | Where Metricbeat sends its events. Defaults to "elasticsearch" because metrics already arrive structured and gain nothing from passing through Logstash. Set it to "logstash" to route them through the pipelines anyway. |
| `beats_metricbeat_modules`<br>**Type**: `list` of `str`<br>**Default**: `['system']` | Metricbeat modules to enable. |
| `beats_metricbeat_loadbalance`<br>**Type**: `bool`<br>**Default**: `true` | Enable load balancing for the Metricbeat Logstash output. |
| `beats_logstash_tls`<br>**Type**: `bool`<br>**Default**: `true` | Ship to Logstash over TLS. The Beats check the certificate of Logstash, including the host name, against beats_tls_cacert and present the client certificate beats_tls_cert with the key beats_tls_key. Logstash needs the same setting in logstash_beats_tls. In a full stack the role creates the certificate and the key. With elasticstack_full_stack false the files have to exist on the Beats hosts when a Beat ships to Logstash, otherwise the role stops. Set it to false for a Logstash that takes the Beats without TLS. |
| `beats_ca_dir`<br>**Type**: `str` | Base directory for the Beats certificate, key and CA file. The role fills it per variant (/opt/ca standalone, /etc/beats/certs in a full stack) if you did not set it. In a full stack the role writes the CA there. With beats_logstash_tls it also writes the generated certificate and key there, and a certificate renewal copies the directory to a backup and deletes it. Point it at a directory that holds nothing else. |
| `beats_tls_key`<br>**Type**: `str`<br>**Default**: `"{{ beats_ca_dir \| default('') }}/{{ inventory_hostname }}-beats.key"` | Path to the Beats private key. Defaults under beats_ca_dir; set it to bring your own. Not used when beats_tls_cert is empty. If it is empty while beats_tls_cert is set, the role stops when a Beat ships to Logstash. |
| `beats_tls_cert`<br>**Type**: `str`<br>**Default**: `"{{ beats_ca_dir \| default('') }}/{{ inventory_hostname }}-beats.crt"` | Path to the Beats certificate, the client certificate for TLS to Logstash. Defaults under beats_ca_dir; set it to bring your own. Set it to "" to ship without a client certificate, to a Logstash with logstash_beats_tls_client_authentication optional or none. |
| `beats_tls_cacert`<br>**Type**: `str`<br>**Default**: `"{{ beats_ca_dir \| default('') }}/ca.crt"` | Path to the CA certificate Beats trusts. Defaults under beats_ca_dir; set it to bring your own. |
| `beats_tls_key_passphrase`<br>**Type**: `str`<br>**Default**: `"BeatsChangeMe"` | Passphrase of the Beats private key. |
| `beats_ssl_verification_mode`<br>**Type**: `str`<br>**Default**: `"full"`<br>**Choices**: `full`, `strict`, `certificate`, `none` | How the Beats verify the certificate of Elasticsearch when they ship to it over TLS, and of Kibana when they load their dashboards over https (ssl.verification_mode). full checks the CA and that the host name or IP is in the certificate. certificate checks only the CA, for certificates without the address the Beats connect to. none turns the check off. |
| `beats_ssl_certificate_authorities`<br>**Type**: `list` of `str`<br>**Default**: `[]` | CA certificates the Beats check the certificate of Elasticsearch against, as paths on the Beats hosts, and the certificate of Kibana unless beats_kibana_ssl_certificate_authorities is set. Leave it empty to let the role decide. With elasticstack_full_stack true it uses the CA the collection created (beats_tls_cacert). With elasticstack_full_stack false it sets no CA, and the Beats trust the CAs installed in the operating system. That is enough when Elasticsearch and Kibana have certificates from a public CA, for example on Elastic Cloud. |
| `beats_elasticsearch_username`<br>**Type**: `str`<br>**Default**: `""` | User the Beats log in to Elasticsearch and Kibana with. When empty, a full stack uses the elastic user. Required with beats_elasticsearch_password when elasticstack_full_stack is false, a Beat ships to Elasticsearch and no beats_elasticsearch_api_key is set. |
| `beats_elasticsearch_password`<br>**Type**: `str`<br>**Default**: `""` | Password of beats_elasticsearch_username. When empty, a full stack uses the generated password of the elastic user. |
| `beats_elasticsearch_api_key`<br>**Type**: `str`<br>**Default**: `""` | API key the Beats log in to Elasticsearch and Kibana with, as id:api_key. When set, the Beats use it instead of beats_elasticsearch_username and beats_elasticsearch_password. |
| `beats_kibana_host`<br>**Type**: `str`<br>**Default**: `""` | URL of the Kibana the Beats load their dashboards into (setup.kibana.host), with http:// or https://, for example https://kibana.example.com:5601. When empty, a full stack uses https with the first host of the inventory group named in elasticstack_kibana_group_name, picked by elasticstack_address_mode and elasticstack_node_address, and elasticstack_kibana_port, as Kibana uses TLS there by default. Set it to the http URL when kibana_tls is false in a full stack. Without a full stack the role writes no setup.kibana then, and a Beat that loads dashboards uses its default 127.0.0.1:5601. The Beats log in with the credentials they use for Elasticsearch. Over https they check the certificate of Kibana with beats_ssl_verification_mode and beats_kibana_ssl_certificate_authorities. |
| `beats_kibana_ssl_certificate_authorities`<br>**Type**: `list` of `str`<br>**Default**: `[]` | CA certificates the Beats check the certificate of Kibana against, as paths on the Beats hosts. When empty, the Beats use the same CAs as for Elasticsearch, see beats_ssl_certificate_authorities. Set it when Kibana has a certificate from another CA than Elasticsearch, for example an own certificate set with kibana_tls_cert in a full stack. |
| `beats_cert_validity_period`<br>**Type**: `int`<br>**Default**: `1095` | Number of days the generated certificates are valid. |
| `beats_cert_expiration_buffer`<br>**Type**: `str`<br>**Default**: `"+30d"` | Renew the certificate when it would expire within this period. Uses the community.crypto check_period format (e.g. "+30d"), not a plain number. |
| `beats_cert_will_expire_soon`<br>**Type**: `bool`<br>**Default**: `false` | Set to true to force renewal of the Beats certificate. Alternatively run the playbook with the renew_beats_cert tag. |

<!-- ANSIBLE DOCSMITH MAIN END -->

## Shared variables

This role also uses the collection-wide `elasticstack_*` variables (e.g. `elasticstack_full_stack`, `elasticstack_variant`, `elasticstack_ca_host`, `elasticstack_ca_pass`, `elasticstack_release`, `elasticstack_version`, `elasticstack_elasticsearch_http_port`, `elasticstack_beats_port`). They are documented centrally with the [elasticstack role](../elasticstack/README.md).
