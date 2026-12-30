# Ansible Role: Elasticsearch

Installs and configures [Elasticsearch](https://www.elastic.co/elasticsearch) on Linux systems. The role manages `elasticsearch.yml` and the JVM configuration (heap and options). It creates a self-signed CA and a certificate for each node, enables transport and HTTP TLS, manages the keystore, and generates the initial passwords; the same CA is reused by the Logstash, Kibana and Beats roles for their own certificates. The transport layer between the nodes trusts only a second CA, which signs nothing but the transport certificates of the nodes, so the certificates of the other components cannot connect to it. It configures cluster discovery for single- or multi-node setups and upgrades the nodes one at a time when you raise `elasticstack_version`.

Elasticsearch has no OSS package; with `elasticstack_variant: oss` the role stops.

## Requirements

* The Elastic repositories configured: use the [`repos`](../repos/README.md) role or provide them yourself.
* The role generates the certificates with the bundled `elasticsearch-certutil` and `openssl`. The required Python library `cryptography` is installed for you by the shared `elasticstack` role.

## Example

```yaml
- name: Install Elasticsearch
  hosts: elasticsearch
  collections:
    - netways.elasticstack
  roles:
    - repos
    - elasticsearch
```

Settings without a dedicated variable go into `elasticsearch_extra_config`. The role writes the mapping at the end of `elasticsearch.yml`.

```yaml
- name: Install Elasticsearch with more settings
  hosts: elasticsearch
  collections:
    - netways.elasticstack
  vars:
    elasticsearch_extra_config:
      indices.memory.index_buffer_size: 20%
      ingest.geoip.downloader.enabled: false
  roles:
    - repos
    - elasticsearch
```

Settings the role writes itself, such as `cluster.name` or `network.host`, do not belong in `elasticsearch_extra_config`. Elasticsearch does not start when `elasticsearch.yml` holds a key twice.

## Tags

Run only parts of the role with `--tags`:

* `certificates`: only generate and distribute the TLS certificates.
* `renew_es_cert`: force renewal of the Elasticsearch node certificates for HTTP and transport.
* `renew_ca`: force renewal of the stack CA, the transport CA and all component certificates. Run it with all roles of the stack at once, a role that is not part of the run keeps its old certificate and CA.

<!-- ANSIBLE DOCSMITH MAIN START -->
## Role variables<a id="variables"></a>

| Variable | Description |
|----------|-------------|
| `elasticsearch_enable`<br>**Type**: `bool`<br>**Default**: `true` | Start and enable the Elasticsearch service. |
| `elasticsearch_config_backup`<br>**Type**: `bool`<br>**Default**: `false` | Keep a backup of elasticsearch.yml whenever the role changes it. |
| `elasticsearch_clustername`<br>**Type**: `str`<br>**Default**: `"elasticsearch"` | Name of the Elasticsearch cluster (cluster.name). |
| `elasticsearch_nodename`<br>**Type**: `str` | Name of this Elasticsearch node (node.name). Defaults to the host's ansible_hostname. |
| `elasticsearch_node_types`<br>**Type**: `list` of `str` | Node roles for this node (node.roles), e.g. master, data, ingest. When unset, Elasticsearch uses its own defaults. See the Elasticsearch node-roles documentation for valid values. |
| `elasticsearch_datapath`<br>**Type**: `str`<br>**Default**: `"/var/lib/elasticsearch"` | Directory where Elasticsearch stores its data (path.data). |
| `elasticsearch_create_datapath`<br>**Type**: `bool`<br>**Default**: `false` | Create the data directory if it does not exist. Useful when you change elasticsearch_datapath. |
| `elasticsearch_logpath`<br>**Type**: `str`<br>**Default**: `"/var/log/elasticsearch"` | Directory where Elasticsearch stores its logs (path.logs). |
| `elasticsearch_create_logpath`<br>**Type**: `bool`<br>**Default**: `false` | Create the log directory if it does not exist. Useful when you change elasticsearch_logpath. |
| `elasticsearch_conf_dir`<br>**Type**: `str`<br>**Default**: `"/etc/elasticsearch/"` | Elasticsearch configuration directory. Used to place the jvm.options.d drop-ins. |
| `elasticsearch_group`<br>**Type**: `str`<br>**Default**: `"elasticsearch"` | OS group that owns the jvm.options.d drop-ins. The service reads them through this group, so it must match the group the package runs the service as (elasticsearch). Changing it is not recommended. |
| `elasticsearch_fs_repo`<br>**Type**: `list` of `str` | Filesystem paths registered as snapshot repositories (path.repo). Every node must reach the same share under the same path. Unset by default. |
| `elasticsearch_heap`<br>**Type**: `int` | JVM heap size of Elasticsearch in GB. The role writes the size as -Xms and -Xmx into jvm.options.d/10-heap.options. Without elasticsearch_heap the role removes 10-heap.options, and Elasticsearch sets the heap size from the roles and the memory of the node. Elastic recommends letting Elasticsearch set the heap size in most production environments. A heap size in elasticsearch_heap should be no more than half of the memory of the node, and no more than 26 GB so that the JVM keeps compressed object pointers on most systems. |
| `elasticsearch_heap_dump_path`<br>**Type**: `str`<br>**Default**: `"/var/lib/elasticsearch"` | Directory for JVM heap dumps (-XX:HeapDumpPath). |
| `elasticsearch_jvm_custom_parameters`<br>**Type**: `list` of `str` | JVM options the role writes into jvm.options.d/90-custom.options, one option per list item, for example ["-Des.networkaddress.cache.ttl=30"]. Without elasticsearch_jvm_custom_parameters the role removes 90-custom.options. |
| `elasticsearch_api_host`<br>**Type**: `str`<br>**Default**: `"localhost"` | Host or IP the role uses for its own Elasticsearch API connection checks. |
| `elasticsearch_network_host`<br>**Type**: `str` | Network addresses Elasticsearch binds to (network.host). Accepts IPs, interface names, or Elasticsearch special values, e.g. "_ens190_,_local_". Defaults to "_local_", "_site_" when unset. |
| `elasticsearch_http_publish_host`<br>**Type**: `str` | Address HTTP clients use to reach this node when sniffing (http.publish_host). Unset by default. |
| `elasticsearch_http_publish_port`<br>**Type**: `int` | HTTP publish port, only needed when it must differ from http.port (http.publish_port). Unset by default. |
| `elasticsearch_transport_port`<br>**Type**: `int` | Port for inter-node transport communication (transport.port). Unset by default. |
| `elasticsearch_seed_hosts`<br>**Type**: `list` of `str` | Seed hosts for cluster discovery (discovery.seed_hosts). Overrides the list the role builds from the elasticsearch group. Unset by default. |
| `elasticsearch_check_calculation`<br>**Type**: `bool`<br>**Default**: `false` | When true, Elasticsearch is not installed, configured, or started: the role runs only the node-role validation and then stops each host (meta: end_host). The validation derives each node's role (master/data/other) from elasticsearch_node_types, groups the nodes, and asserts an odd number of master-eligible nodes (required for a valid quorum). Requires elasticsearch_node_types. Useful as a pre-flight inventory/topology check (before scaling or in CI) without a full deployment. |
| `elasticsearch_jna_workaround`<br>**Type**: `bool`<br>**Default**: `false` | Work around systems where JNA cannot load its native library. WARNING this rewrites the sysconfig/default file and overwrites ES_JAVA_OPTS. |
| `elasticsearch_rolling_restart_enable`<br>**Type**: `bool`<br>**Default**: `true` | Restart the nodes one after the other when their configuration, certificates or JVM options change, so the cluster stays available. Before each node the role waits up to 25 minutes for a green cluster and allows only primary shards to be allocated, afterwards it waits until the node is back in the cluster. A single node cluster restarts directly. The node by node restart calls the API as the elastic user, without the password (no passwords file on the CA host) all nodes restart at the same time. With false all nodes restart at the same time. Changes the nodes cannot take one after the other need this, for example a new elasticsearch_clustername, because a node only joins nodes with the same cluster name. |
| `elasticsearch_security_enrollment`<br>**Type**: `bool` | Control node/Kibana enrollment on a node autoconfigured for security (xpack.security.enrollment.enabled). Unset by default. |
| `elasticsearch_ml_enabled`<br>**Type**: `bool`<br>**Default**: `true` | Enable Machine Learning (xpack.ml.enabled). |
| `elasticsearch_bootstrap_pw`<br>**Type**: `str`<br>**Default**: `"PleaseChangeMe"` | Bootstrap password stored in the keystore. Only takes effect when Elasticsearch is initialised for the first time; later changes do not update it. |
| `elasticsearch_ssl_verification_mode`<br>**Type**: `str`<br>**Default**: `"full"`<br>**Choices**: `full`, `certificate`, `none` | How certificates presented by the other party are verified (xpack.security.transport.ssl.verification_mode). |
| `elasticsearch_tls_key_passphrase`<br>**Type**: `str`<br>**Default**: `"PleaseChangeMeIndividually"` | Passphrase for the generated Elasticsearch certificates. Overridden by elasticstack_cert_pass when that is set. |
| `elasticsearch_cert_validity_period`<br>**Type**: `int`<br>**Default**: `1095` | Number of days the generated certificates are valid. |
| `elasticsearch_cert_expiration_buffer`<br>**Type**: `int`<br>**Default**: `30` | Renew the HTTP and the transport certificate of a node when the remaining validity (in days) of one of them drops below this value. |
| `elasticsearch_cert_will_expire_soon`<br>**Type**: `bool`<br>**Default**: `false` | Set to true to force renewal of the HTTP and the transport certificates of the nodes. Alternatively run the playbook with the renew_es_cert tag. |
| `elasticsearch_extra_config`<br>**Type**: `dict` | Other elasticsearch.yml settings as a mapping, for example indices.memory.index_buffer_size or ingest.geoip.downloader.enabled. The role writes the mapping at the end of elasticsearch.yml. Settings the role writes itself, such as cluster.name, do not belong in elasticsearch_extra_config. Elasticsearch does not start when elasticsearch.yml holds a key twice. The Example section of the role README shows how to write the mapping. Unset by default. |
| `elasticsearch_initialized_file`<br>**Type**: `str`<br>**Default**: `"{{ elasticstack_initial_passwords \| default('') \| dirname }}/cluster_initialized"` | Marker file the role writes once the cluster is initialised, used to detect an existing setup. Advanced; usually left at its default. |
| `elasticsearch_freshstart`<br>**Type**: `dict`<br>**Default**: `{'changed': False}` | Internal state used by the role to detect a fresh install. Do not set manually. |
| `elasticsearch_freshstart_security`<br>**Type**: `dict`<br>**Default**: `{'changed': False}` | Internal state used by the role to detect a fresh security setup. Do not set manually. |

<!-- ANSIBLE DOCSMITH MAIN END -->

## Shared variables

This role also uses the collection-wide `elasticstack_*` variables (e.g. `elasticstack_full_stack`, `elasticstack_variant`, `elasticstack_release`, `elasticstack_ca_host`, `elasticstack_ca_pass`, `elasticstack_ca_dir`, `elasticstack_elasticsearch_http_port`, `elasticstack_initial_passwords`). They are documented centrally with the [elasticstack role](../elasticstack/README.md).
