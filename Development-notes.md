# Interfaces
What information is required as input to the cluster/nodes.

Groups:
 - `login`
 - `compute`
 - `control`

Group/host vars:

Odd things
- For smslabs, control node needs to know login private IP because `openondemand_servername` is defined using it in [group_vars/all/openondemand.yml](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/environments/smslabs-example/inventory/group_vars/all/openondemand.yml) as we use SOCKS proxy to access. But generally, `grafana` (default: control) will need to know openondemand (default: login) external address.

Full list for `everything` cluster is shown below.

Note that `api_address` and `internal_address` for hosts both [default to](https://github.com/stackhpc/ansible-slurm-appliance/blob/093c54f898631d7adad5711ac88fb0c8d05f902d/environments/common/inventory/group_vars/all/defaults.yml) `inventory_hostname`.

- `openhpc_cluster_name`: Cluster name. **No default, must be set**.
  - Required for all `openhpc` hosts [here](https://github.com/stackhpc/ansible-role-openhpc/blob/cc318762ffc4aa4a38da1d94b357e19eb9009e06/tasks/runtime.yml#L2), but I think this is over-broad: actually probably only control host & [db host](https://github.com/stackhpc/ansible-role-openhpc/blob/b3b4f44273b2bc91f66d7445a236401ef28ae854/tasks/post-configure.yml) ( openhpc.enable=database) should require it.
  - **NB:** slurm.conf templating assumes this is only done on a single controller!

- `openhpc_slurm_control_host`: Slurmctld address. Default in common:all:openhpc = `{{ groups['control'] | first }}`.
  - **NB:** maybe should use `.internal_address`?
  - Required for all `openhpc` hosts. Is needed as `delegate_to` so must be an inventory_hostname. Is also used as address of slurm controller, which is overloading it really
  - Note Slurm assumes slurmdbd and slurm.conf are in same directory, how does this work configless?
  - For `slurmd` nodes, we could rewrite [/etc/sysconfig/slurmd](https://github.com/stackhpc/ansible-role-openhpc/blob/master/tasks/runtime.yml#L143) using cloud-config's `write_files`. Note this works as the (upstream) [unit file](https://github.com/SchedMD/slurm/blob/master/etc/slurmd.service.in#L11) (installed to `/usr/lib/systemd/system/slurmd.service`) specifies the above `EnvironmentFile` path, and uses env vars in `ExecStart`.

- `openhpc_slurm_partitions`: Partition definitions. Default in common:all:openhpc is single 'compute' partition. **NB:** requires group `"{{ openhpc_cluster_name }}_compute"` in environment inventory. Could check groups during validation??
  - Host requirements & comments as above (but for control only)

- `nfs_server`. Default in common:all:nfs is ``nfs_server_default`` -> `"{{ hostvars[groups['control'] | first ].internal_address }}"`. Required for all clients.
  - For client nodes, could rewrite `fstab` (done by `https://github.com/stackhpc/ansible-role-cluster-nfs/blob/master/tasks/nfs-clients.yml`) using cloud-config's [mount](https://cloudinit.readthedocs.io/en/latest/topics/examples.html#adjust-mount-points-mounted) module.


- `elasticsearch_address`: Default in common:all:defaults is `{{ hostvars[groups['opendistro'].0].api_address }}`. Required for `filebeat` and `grafana` hosts.
  - Usage: [usage search](https://github.com/stackhpc/ansible-slurm-appliance/search?q=elasticsearch_address)
  - [ansible/roles/filebeat/tasks/config.yml](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/filebeat/tasks/config.yml) templates out from `filebeat_config_path` [which is](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/environments/common/inventory/group_vars/all/filebeat.yml) [environments/common/files/filebeat/filebeat.yml]https://github.com/stackhpc/ansible-slurm-appliance/blob/main/environments/common/files/filebeat/filebeat.yml). This contains:
  
```    
output.elasticsearch:
  hosts: ["{{ elasticsearch_address }}:9200"]
  protocol: "https"
  ssl.verification_mode: none
  username: "admin"
  password: "{{ vault_elasticsearch_admin_password }}"
```

([docs](https://www.elastic.co/guide/en/beats/filebeat/current/elasticsearch-output.html)). Looks like these [support](https://www.elastic.co/guide/en/beats/libbeat/8.2/config-file-format-env-vars.html) environment vars, so potentially could set this using a systemd unit file fragment. The current systemd unit file is in the appliance - [ansible/roles/filebeat/templates/filebeat.service.j2](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/filebeat/templates/filebeat.service.j2)


- `prometheus_address`: Default in common:all:defaults is `{{ hostvars[groups['prometheus'].0].api_address }}` Required for `prometheus` and `grafana` hosts - [link](https://github.com/stackhpc/ansible-slurm-appliance/search?q=prometheus_address)

- `openondemand_address`: Default in common:all:defaults is `{{ hostvars[groups['openondemand'].0].api_address if groups['openondemand'] | count > 0 else '' }}`. Required for [prometheus](https://github.com/stackhpc/ansible-slurm-appliance/blob/4352108e8fee9e46a01e89e33183030bfaf6e626/environments/common/inventory/group_vars/all/openondemand.yml#L160) host - **NB** this should probably be in prometheus group vars.

- `grafana_address`: Default in common:all:grafana is `{{ hostvars[groups['grafana'].0].api_address }}`. Required for grafana host [link](https://github.com/stackhpc/ansible-slurm-appliance/search?q=grafana_address).
  - This should probably be moved to common:all:defaults in line with other service endpoints

- `openondemand_servername`: **Non-functional default `''`, must be set**. Required for `openondemand` host and `grafana` host [link](https://github.com/stackhpc/ansible-slurm-appliance/blob/57c56f64919abbe800fb974d185a834b68dc292a/environments/common/inventory/group_vars/all/grafana.yml#L16) when both grafana and openondemand exist (which they do for `everything`). **NB** this probably requires either a) a FIP or b) a fixed IP when using SOCKS proxy. For latter case this means the control host needs to have the login node's fixed IP available.

- All the secrets in environment:all:secrets - see secret role's [defaults](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/passwords/defaults/main.yml):
   - grafana, elasticsearch, mysql (x2) passwords (all potentially depending on group placement)
   - `vault_openhpc_mungekey` -> `openhpc_munge_key' (for all openhpc nodes):
     - could rewrite [/etc/munge/munge.key](https://github.com/stackhpc/ansible-role-openhpc/blob/master/tasks/runtime.yml#L46) using cloud-init `write_files`.

# Running install tasks only
Which roles can we ONLY run the install tasks from, to build a cluster-independent(*)/no-config image?

In-appliance roles:
- basic_users: n/a
- block_devices: n/a
- filebeat: n/a but downloads Docker container at [service start](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/filebeat/templates/filebeat.service.j2#L15))
- grafana-dashboards: Downloads [grafana dashboards](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/grafana-dashboards/tasks/main.yml#L35)
- grafana-datasources: n/a
- hpctests: n/a but reqd. packages are installed as part of `openhpc_default_packages`.
- opendistro: n/a but downloads Docker container at [service start](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/opendistro/templates/opendistro.service.j2#L12).
- openondemand:
  - `main.yml` [unnamed task](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/openondemand/tasks/main.yml#L100) does rpm installs using [osc.ood:install-rpm.yml](https://github.com/OSC/ood-ansible/blob/master/tasks/install-rpm.yml)
  - `main.yml` [unnamed task](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/openondemand/tasks/main.yml#L17) does rpm installs using [pam_auth.yml](https://github.com/stackhpc/ansible-slurm-appliance/blob/main/ansible/roles/openondemand/tasks/pam_auth.yml).
  - `main.yml` [unnamed task] does git downloads using [osc.ood:install-apps.yml](https://github.com/OSC/ood-ansible/blob/master/tasks/install-apps.yml)
  - `jupyter_compute.yml`: Does package installs
  - `vnc_compute.yml`: Does package installs
- passwords: n/a
- podman: `prereqs.yml` Does package installs

Out of appliance roles:
- stackhpc.nfs: [main.yml(https://github.com/stackhpc/ansible-role-cluster-nfs/blob/master/tasks/main.yml) installs packages.
- stackhpc.openhpc: Required and `openhpc_packages` (see above) installed in [install.yml](https://github.com/stackhpc/ansible-role-openhpc/blob/master/tasks/install.yml) but requires `openhpc_slurm_service` fact set from `main.yml`.
- cloudalchemy.node_exporter:
  - [install.yml](https://github.com/stackhpc/ansible-node-exporter/blob/master/tasks/install.yml) does binary download from github but also propagation. Could pre-download it and use `node_exporter_binary_local_dir` but install.yml still needs running as it does user creation too.
  - [selinux.yml](https://github.com/stackhpc/ansible-node-exporter/blob/master/tasks/selinux.yml) also does package installations
- cloudalchemy.blackbox-exporter: Currently unused.
- cloudalchemy.prometheus: [install.yml](https://github.com/cloudalchemy/ansible-prometheus/blob/master/tasks/install.yml). Same comments as for `cloudalchemy.node_exporter` above.
- cloudalchemy.alertmanager: Currently unused.
- cloudalchemy.grafana: [install.yml](https://github.com/cloudalchemy/ansible-grafana/blob/master/tasks/install.yml) does package updates.
- geerlingguy.mysql: [setup-RedHat.yml](setup-RedHat.yml) does package updates BUT needs [variables.yml](https://github.com/geerlingguy/ansible-role-mysql/blob/master/tasks/variables.yml) running to load appropriate variables.
- jriguera.configdrive: Unused, should be deleted.
- osc.ood: See `openondemand` above.

* It's not really cluster-independent as which features are turned on where may vary.


