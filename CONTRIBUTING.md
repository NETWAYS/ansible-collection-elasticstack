# Contributing

Every kind of contribution is welcome. This page describes what we need from a pull request so that reviewing it does not take longer than writing it.

## Before you build something

There is no written scope for this collection. It gets what is useful and what helps from an automation point of view, and that is easier to answer per case than in the abstract. Please open an issue for anything bigger than a bug fix and we will say yes or no before you invest the work.

For now all pull requests go against `main`.

## What a pull request needs

* **One topic per pull request.** Touching several roles is fine when it is the same change in each of them, for example the same fix applied to beats, logstash, kibana and elasticsearch. A pull request that bundles unrelated changes gets sent back.
* **A description that says precisely what changes and why.** This is required, not optional. A pull request whose purpose can only be reconstructed from the diff gets sent back.
* **Evidence that it was tested**, against the new feature or fix and against what sits next to it. Please say which Elastic Stack release and which ansible-core version you tested with.
* **New or changed variables** follow "Naming variables" and belong in the role's `meta/argument_specs.yml` and in its README table, otherwise the documentation drifts apart from the code. See "Documenting role variables" below.
* **Comments on anything that is not obvious.** Six months later nobody remembers what a clever condition was for, and then it gets analysed again from scratch.
* **A changelog fragment.** See below.
* If a change **claims something about how Elastic behaves**, please link the Elastic documentation for it.


## Changelog fragments

The changelog is not generated from commit messages. It is assembled from small files that each pull request brings along, so that the description is written by the person who knows what changed rather than reconstructed months later at release time.

Add one **new** file per pull request under `changelogs/fragments/`. Name it after the issue or the change, for example `546_rolling_upgrade.yml`. Do not put your entry into an existing fragment and do not rename or delete one, so that every entry stays traceable to the pull request that introduced it. The pipeline rejects both.

```yaml
# changelogs/fragments/546_rolling_upgrade.yml
bugfixes:
  - Raising ``elasticstack_version`` no longer upgrades all Elasticsearch nodes at once
    (https://github.com/NETWAYS/ansible-collection-elasticstack/issues/546).
```

Available sections, one or more per file:

| Section | Use it for |
|---|---|
| `major_changes` | Changes that affect how the collection is used as a whole |
| `minor_changes` | New variables, new options, improved behaviour |
| `breaking_changes` | Anything users have to adapt to, for example a renamed variable |
| `deprecated_features` | Something that still works but will be removed |
| `removed_features` | Something previously deprecated that is now gone |
| `security_fixes` | Fixes with a security impact |
| `bugfixes` | Wrong or broken behaviour that now works |
| `known_issues` | Problems shipped with the release on purpose |
| `trivial` | Not rendered into the changelog. See below |

Fragments are consumed at release time: `antsibull-changelog release` folds them into the changelog and deletes them, so the directory is empty again after every release. That is why a new file is always the right answer, never an edit to an existing one.

### Changes that do not belong in the changelog

Some changes are not worth telling users about. They still need a fragment, but the entry goes into the `trivial` section, which is not rendered into the changelog:

```yaml
# changelogs/fragments/fix_comment_typo.yml
trivial:
  - Fixed a typo in a comment in the elasticsearch role.
```

Typical cases for `trivial`:

* documentation wording, typos and formatting
* CI and workflow changes
* test and Molecule scenario changes
* refactoring with no visible effect on behaviour
* dependency bumps of test tooling

If you are unsure whether something is trivial, ask in the pull request. It is easier to move an entry than to notice a missing one after the release.

## Naming variables

A variable name says what the variable does or what value the variable holds. Elastic setting names do not decide the name. The description in `meta/argument_specs.yml` names the Elastic setting in parentheses, for example "Enable Machine Learning (xpack.ml.enabled)."

1. **Prefix.** A variable starts with the name of the role the variable belongs to, for example `kibana_`. A variable read by several roles starts with `elasticstack_`.
2. **Switches** have the form `<prefix>_<verb>_<subject>` and are always positive, so no `no_` or `disable_`.
   * `enable` turns something on, for example TLS in `kibana_enable_tls` or machine learning in `elasticsearch_enable_ml`.
   * `manage` means the role takes care of a component or a group of settings as a whole, for example Filebeat in `beats_manage_filebeat` or the logging settings in `kibana_manage_logging`.
   * Any other switch uses the verb that says exactly what happens, for example `elasticsearch_create_log_dir`, `elasticstack_renew_ca` or `elasticstack_hide_secrets`.
3. **Values** have the form `<prefix>_<subject>_<property>`, for example `kibana_tls_cert_file`, `elasticsearch_heap_size` or `beats_kibana_url`. The property is plural for a list, as in `beats_elasticsearch_hosts` or `elasticsearch_snapshot_repo_dirs`, and singular for a single value.
4. **Paths** end in `_file` or `_dir`, lists of paths in `_files` or `_dirs`. `_path` is only for a value that may be a file or a directory, such as `elasticsearch_heap_dump_path`. A file name without a directory ends in `_file_name`, such as `kibana_log_file_name`.
5. **Secrets** end in `_password`, also when the secret protects a key or a keystore. The words before `_password` name what the secret protects, as in `elasticstack_ca_key_password`.
6. **One term, one word.**
   * `tls` instead of `ssl`, `cert` instead of `certificate` and `config` instead of `conf` or `yaml`.
   * `ca_file` for one file with CA certificates and `ca_files` for a list of CA certificate files, instead of `cacert` or `certificate_authorities`.
   * `log` in the names of values, as in `kibana_log_level`, and `logging` in switches, as in `kibana_enable_console_logging`.
   * Words are separated by `_` and never run together, so `log_level` and not `loglevel`.
7. **Units** go into the name only when `type:` and the description do not carry the unit. `kibana_cert_expiration_buffer` has `type: int` and a description that says "in days", so the name has no `_days`.
8. **Internal variables** never appear in `defaults/` or in `meta/argument_specs.yml`. The prefix shows in a task where a value comes from.
   * `__<role>_<name>` for `register`, `set_fact`, task and block `vars:` and `loop_var`.
   * `_<role>_<name>` for `vars/main.yml`.
   * `<role>` is the role that sets the value.
   * Variables that Ansible sets itself keep their names, such as `inventory_hostname`, `ansible_check_mode` or `ansible_facts`. Facts are read through `ansible_facts`, for example `ansible_facts['hostname']` and not `ansible_hostname`.
9. **A role never writes a user variable.** A value the role derives from user input goes into `vars/main.yml` as `_<role>_<name>`. A value that needs a task result goes into a `set_fact` as `__<role>_<name>`. A default in `defaults/main.yml` may compute the value directly when the expression only needs the inventory and other user variables.
10. **A removed name never comes back with a different purpose.** A playbook that still sets the old name would otherwise change behaviour without any message.

## Documenting role variables

Role variables are documented from each role's `meta/argument_specs.yml`, which is the single source of truth. When your pull request changes a role's variables:

1. Update that role's `meta/argument_specs.yml` with type, default and description.
2. Regenerate the README variable table. Please do **not** edit it by hand. The table is produced by [ansible-docsmith](https://github.com/foundata/ansible-docsmith), install it with `pip install ansible-docsmith` if you do not have it:

   ```bash
   ansible-docsmith generate roles/<role> --no-defaults --template-readme .docsmith/readme.md.j2
   ```

3. Commit the regenerated `README.md` together with your change.

The `Test Documentation` workflow checks that each README matches its `argument_specs.yml` and fails the pull request if they drift apart.

## Documenting modules

Modules document themselves through the `DOCUMENTATION`, `EXAMPLES` and `RETURN` blocks in their own file. That is the only place, so there is nothing to keep in sync. Check your changes with `ansible-doc netways.elasticstack.<module>`.

Shared code under `plugins/module_utils/` has no such block, because `ansible-doc` does not read it. Those functions are described in [plugins/module_utils/README.md](plugins/module_utils/README.md), please keep it current when you change them.

## Tags

Every tag listed in a role README has to work on its own. `--tags <tag>` must not fail because a task it depends on was skipped.

* A `set_fact` task that only builds variables and cannot fail gets `tags: always`. The variables then exist in every run, and the task does not need to be touched when other tasks that read them get new tags.
* A task that can stop the run, such as `assert` or `fail`, gets the same tags as the tasks it protects.
* A task that changes the host and registers a result other tasks read gets the tags of those tasks.

## Testing

Besides testing your change against a real setup, the repository has Molecule scenarios that exercise the whole stack, and it checks for ansible-lint and yamllint errors. To run the linters locally there is a `makefile`:

```bash
make
```

## Releasing

Maintainers only. See [RELEASE.md](RELEASE.md).
