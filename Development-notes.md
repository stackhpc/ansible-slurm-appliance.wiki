# Interfaces
Moved to [here](https://docs.google.com/document/d/1-CIvCVwDDHJapF9pFqfnhCn1bcmIwN0P1Ny-Z-R7KWU/edit?usp=sharing)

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


