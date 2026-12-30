# Ansible Role: Kibana

Installs and configures [Kibana](https://www.elastic.co/kibana) on Linux systems. The role manages `kibana.yml` and serves the Kibana web interface over TLS by default. In a full stack setup together with the elasticsearch role, it also configures the connection to Elasticsearch, both the TLS trust and the `kibana_system` credentials, using the Elasticsearch CA, and creates the certificate for the Kibana web interface from that CA.

## Requirements

* The Elastic repositories configured: use the [`repos`](../repos/README.md) role or provide them yourself.
* Without a full stack setup: a certificate and key for the Kibana web interface, set with `kibana_tls_cert` and `kibana_tls_key`, or `kibana_tls: false` to serve plain http. In a full stack setup the role uses a certificate from the Elasticsearch CA, which browsers do not trust. For browser access set a certificate from a CA your users trust (corporate PKI or a public CA), and that CA in `beats_kibana_ssl_certificate_authorities` so that the Beats can load their dashboards.

## Example

```yaml
- name: Install Kibana
  hosts: kibana
  collections:
    - netways.elasticstack
  roles:
    - repos
    - kibana
```

By default Kibana only logs to the journal, readable with `journalctl -u kibana`. Set `kibana_manage_logging` to write a log file that Kibana rotates itself, no logrotate needed:

```yaml
- name: Install Kibana with file logging
  hosts: kibana
  collections:
    - netways.elasticstack
  vars:
    kibana_manage_logging: true
    kibana_logpath: /var/log/kibana
    kibana_loglevel: info
    kibana_logging_rotate_size: 100mb
    kibana_logging_rotate_keep: 10
  roles:
    - repos
    - kibana
```

This writes `/var/log/kibana/kibana.log` in a human readable layout and keeps ten rotated files. Set `kibana_logging_layout` to `json` when a log shipper reads the file, and `kibana_logging_console` to `false` to stop logging to the journal as well.

Settings without a dedicated variable go into `kibana_extra_config`. The role writes the mapping at the end of `kibana.yml`.

```yaml
- name: Install Kibana with more settings
  hosts: kibana
  collections:
    - netways.elasticstack
  vars:
    kibana_extra_config:
      server.name: kibana-prod
      elasticsearch.requestTimeout: 60000
  roles:
    - repos
    - kibana
```

Settings the role writes itself, such as `server.port` or `server.ssl.enabled`, do not belong in `kibana_extra_config`. Kibana does not start when `kibana.yml` holds a key twice.

## Tags

Run only parts of the role with `--tags`:

* `certificates`: only generate and distribute the TLS certificates.
* `renew_kibana_cert` / `renew_ca`: force renewal of the Kibana certificate.

The certificate tags only act in a full stack setup, where the collection creates the certificates from its own CA. With `kibana_tls_cert` and `kibana_tls_key` set, or with `kibana_tls: false`, the role creates no certificate for Kibana, so `renew_kibana_cert` has nothing to renew. `renew_ca` also needs the elasticsearch role in the same run, which renews the CA.

<!-- ANSIBLE DOCSMITH MAIN START -->
## Role variables<a id="variables"></a>

| Variable | Description |
|----------|-------------|
| `kibana_enable`<br>**Type**: `bool`<br>**Default**: `true` | Start and enable the Kibana service. |
| `kibana_config_backup`<br>**Type**: `bool`<br>**Default**: `true` | Keep a backup of kibana.yml whenever the role changes it. |
| `kibana_elasticsearch_hosts`<br>**Type**: `list` of `str` | Elasticsearch hosts Kibana connects to. When it is not set, the role fills it with the addresses of the hosts in the inventory group named in elasticstack_elasticsearch_group_name, picked by elasticstack_address_mode and elasticstack_node_address, or with localhost if that group does not exist. |
| `kibana_sniff_on_start`<br>**Type**: `bool`<br>**Default**: `false` | Ask Elasticsearch for the list of nodes at startup (elasticsearch.sniffOnStart). |
| `kibana_sniff_on_connection_fault`<br>**Type**: `bool`<br>**Default**: `false` | Update the list of Elasticsearch nodes on connection fault (elasticsearch.sniffOnConnectionFault). |
| `kibana_sniff_interval`<br>**Type**: `str` | Interval between sniffing attempts (elasticsearch.sniffInterval, in milliseconds). Unset by default. |
| `kibana_encryption_key`<br>**Type**: `str`<br>**Default**: `""` | Key Kibana encrypts the login sessions with (xpack.security.encryptionKey), at least 32 characters. All Kibana instances need the same key. Leave it empty to let the role create it. In a full stack the role creates it once on elasticstack_ca_host in elasticstack_ca_dir, otherwise once on the first host of the inventory group named in elasticstack_kibana_group_name in /etc/kibana. A created key lives only in that file. When the key changes, all users have to log in again. |
| `kibana_saved_objects_encryption_key`<br>**Type**: `str`<br>**Default**: `""` | Key Kibana encrypts secrets in saved objects with, such as the credentials of connectors (xpack.encryptedSavedObjects.encryptionKey), at least 32 characters. All Kibana instances need the same key. Leave it empty to let the role create it like kibana_encryption_key. Do not change it, Kibana cannot read the secrets it encrypted with an earlier key. Set it when the host that keeps the created key may be rebuilt. |
| `kibana_tls`<br>**Type**: `bool`<br>**Default**: `true` | Enable TLS on the Kibana server itself (server.ssl), for browsers and API clients such as the Beats. With false, browser logins and the credentials the Beats send in setup.kibana go over plain http. When elasticstack_full_stack is true and kibana_tls_cert and kibana_tls_key are empty, Kibana uses the certificate the role creates from the stack CA (ansible_hostname-kibana.p12). Otherwise set kibana_tls_cert and kibana_tls_key, or set kibana_tls to false to serve plain http. In a full stack the Beats load their dashboards over https; when kibana_tls is false there, set beats_kibana_host to the http URL of Kibana. |
| `kibana_tls_cert`<br>**Type**: `str`<br>**Default**: `""` | Path to an own PEM certificate for the Kibana server TLS, instead of the certificate the role creates. Set it together with kibana_tls_key. In a full stack the Beats check the Kibana certificate against the stack CA by default; for an own certificate from another CA, set beats_kibana_ssl_certificate_authorities to that CA. |
| `kibana_tls_key`<br>**Type**: `str`<br>**Default**: `""` | Path to the private key of kibana_tls_cert. The key must not be encrypted. |
| `kibana_tls_key_passphrase`<br>**Type**: `str`<br>**Default**: `"PleaseChangeMe"` | Passphrase of the certificate the role creates (ansible_hostname-kibana.p12, full stack). With kibana_tls it is also the keystore password in kibana.yml. Overridden by elasticstack_cert_pass when that is set. |
| `kibana_cert_validity_period`<br>**Type**: `int`<br>**Default**: `1095` | Number of days the generated certificates are valid. |
| `kibana_cert_expiration_buffer`<br>**Type**: `int`<br>**Default**: `30` | Renew the certificate when its remaining validity (in days) drops below this value. |
| `kibana_cert_will_expire_soon`<br>**Type**: `bool`<br>**Default**: `false` | Set to true to force renewal of the Kibana certificate. Alternatively run the playbook with the renew_kibana_cert tag. |
| `kibana_manage_logging`<br>**Type**: `bool`<br>**Default**: `false` | Manage Kibana's own logging configuration and write log files to disk. When disabled, Kibana keeps its default behaviour and only logs to the journal. |
| `kibana_logpath`<br>**Type**: `str`<br>**Default**: `"/var/log/kibana"` | Directory for the Kibana log files. The role creates it for the kibana user when kibana_manage_logging is enabled. |
| `kibana_logfile`<br>**Type**: `str`<br>**Default**: `"kibana.log"` | Name of the log file inside kibana_logpath. |
| `kibana_loglevel`<br>**Type**: `str`<br>**Default**: `"info"`<br>**Choices**: `all`, `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `off` | Log level of the root logger (logging.root.level). |
| `kibana_logging_layout`<br>**Type**: `str`<br>**Default**: `"pattern"`<br>**Choices**: `pattern`, `json` | Layout of the log file. Use "pattern" for human readable logs and "json" when the file is picked up by a log shipper. |
| `kibana_logging_console`<br>**Type**: `bool`<br>**Default**: `true` | Keep logging to the console (and therefore the journal) in addition to the log file. Set to false to log to the file only. |
| `kibana_logging_rotate_policy`<br>**Type**: `str`<br>**Default**: `"size-limit"`<br>**Choices**: `size-limit`, `time-interval` | Rotation policy of the log file. Kibana supports only one policy per appender, either by size (kibana_logging_rotate_size) or by time (kibana_logging_rotate_interval). |
| `kibana_logging_rotate_size`<br>**Type**: `str`<br>**Default**: `"100mb"` | Size at which the log file is rotated. Only used when kibana_logging_rotate_policy is "size-limit". |
| `kibana_logging_rotate_interval`<br>**Type**: `str`<br>**Default**: `"24h"` | Interval at which the log file is rotated. Only used when kibana_logging_rotate_policy is "time-interval". |
| `kibana_logging_rotate_keep`<br>**Type**: `int`<br>**Default**: `10` | Number of rotated log files to keep (strategy max). |
| `kibana_extra_config`<br>**Type**: `dict` | Other kibana.yml settings as a mapping, for example server.name or elasticsearch.requestTimeout. The role writes the mapping at the end of kibana.yml. Settings the role writes itself, such as server.port, do not belong in kibana_extra_config. Kibana does not start when kibana.yml holds a key twice. The Example section of the role README shows how to write the mapping. Unset by default. |
| `kibana_freshstart`<br>**Type**: `dict`<br>**Default**: `{'changed': False}` | Internal state used by the role to detect a fresh install. Do not set manually. |

<!-- ANSIBLE DOCSMITH MAIN END -->

## Shared variables

This role also uses the collection-wide `elasticstack_*` variables (e.g. `elasticstack_full_stack`, `elasticstack_variant`, `elasticstack_release`, `elasticstack_ca_host`, `elasticstack_ca_pass`, `elasticstack_kibana_host`, `elasticstack_kibana_port`, `elasticstack_elasticsearch_http_port`). They are documented centrally with the [elasticstack role](../elasticstack/README.md).
