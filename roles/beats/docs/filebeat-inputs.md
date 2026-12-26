# Filebeat inputs

The role writes each entry of `beats_filebeat_inputs` unchanged under `filebeat.inputs` in `/etc/filebeat/filebeat.yml`. Each entry takes the options of the input type named in `type`, see [Configure inputs](https://www.elastic.co/docs/reference/beats/filebeat/configuration-filebeat-options) for the input types and the options of each type. Values encrypted with Ansible Vault end up as plain text in the file, which only root can read.

The default reads the system log files.

```yaml
beats_filebeat_inputs:
  - type: filestream
    id: messages-filestream
    paths:
      - /var/log/messages
      - /var/log/syslog
```

A list of your own replaces the default. Add the `messages-filestream` entry of the default to your list to read the system log files as well. Modules go into `beats_filebeat_modules`, see [Beats modules](beats-modules.md).

## Input ids

Filestream and journald inputs store the read position under the input `id`. An input with a new `id` reads the files or the journal from the beginning and ships the content a second time. Every filestream input needs a unique `id`.

## Examples

### Log files with multiline messages and fields

```yaml
beats_filebeat_inputs:
  - type: filestream
    id: app-filestream
    paths:
      - /var/log/app/*.log
    parsers:
      - multiline:
          type: pattern
          pattern: '^[[:space:]]+(at|\.{3})[[:space:]]+\b|^Caused by:'
          negate: false
          match: after
    fields:
      environment: production
```

See the [filestream input](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-filestream) and [Manage multiline messages](https://www.elastic.co/docs/reference/beats/filebeat/multiline-examples).

### Journald

```yaml
beats_filebeat_inputs:
  - type: journald
    id: sshd
    include_matches.match:
      - _SYSTEMD_UNIT=sshd.service
```

See the [journald input](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-journald).

### Syslog over TCP and UDP

```yaml
beats_filebeat_inputs:
  - type: tcp
    host: "0.0.0.0:514"
    max_message_size: 10MiB
  - type: udp
    host: "0.0.0.0:514"
    max_message_size: 10MiB
```

See the [TCP input](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-tcp) and the [UDP input](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-udp).

### MySQL and MariaDB slow log

```yaml
beats_filebeat_inputs:
  - type: filestream
    id: mysql-slowlog-filestream
    paths:
      - /var/log/mysql/*-slow.log
    parsers:
      - multiline:
          pattern: '^\#[[:space:]]Time'
          negate: true
          match: after
    fields:
      mysql:
        logtype: slowquery
    fields_under_root: true
```

## Earlier input variables

Earlier versions of the role built the inputs from separate variables. The table lists the entry that gives the same input for each earlier variable, and the ids in the entries keep the read positions.

| Earlier variable | Entry in `beats_filebeat_inputs` |
| --- | --- |
| `beats_filebeat_log_input`, `beats_filebeat_log_inputs` | A filestream input for each key with `id: <key>-filestream`, the `paths` and `fields` of the key, and the `multiline` of the key as a parser as in [Log files with multiline messages and fields](#log-files-with-multiline-messages-and-fields), no entry when `beats_filebeat_log_input` was false |
| `beats_filebeat_mysql_slowlog_input` | The entry in [MySQL and MariaDB slow log](#mysql-and-mariadb-slow-log) |
| `beats_filebeat_syslog_tcp`, `beats_filebeat_syslog_udp` and the port variables | The entries in [Syslog over TCP and UDP](#syslog-over-tcp-and-udp) with the port in `host` |
| `beats_filebeat_journald`, `beats_filebeat_journald_inputs` | A journald input for each key with the `id` of the key and the matches of the key under `include_matches.match` |
| `beats_fields` | `fields` in each input that should carry the fields |
| `beats_filebeat_take_over` | `take_over: true` in the filestream input, see [Upgrading from log inputs](#upgrading-from-log-inputs) |

## Upgrading from log inputs

Older versions of the role generated `log` inputs. A filestream input does not use the read positions of a `log` input, so without further steps Filebeat reads every file again from the beginning and ships the content a second time.

With `take_over: true` in a filestream input Filebeat continues each file where the old `log` input stopped. Filebeat takes over the files that match the `paths` of the filestream input. In Filebeat 8.19 take over is beta, and Filebeat keeps a backup of the registry in `registry.path/filebeat`. Filebeat 9.1 added `take_over.enabled` as the new syntax and still accepts `take_over: true` for migrating from `log` inputs. Once all hosts are migrated, the option can go.

See [Migrate `log` input configurations to `filestream`](https://www.elastic.co/docs/reference/beats/filebeat/migrate-to-filestream).
