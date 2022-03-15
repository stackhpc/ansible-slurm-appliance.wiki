Development notes about what information is required as input to the cluster/nodes.

Groups:
 - `login`
 - `compute`
 - `control`

Group/host vars:

- Cluster name. Var `openhpc_cluster_name`. REQUIRED in environment inventory
- Slurmctld address. Var `openhpc_slurm_control_host`. Default in common:all:openhpc = `{{ groups['control'] | first }}`. **NB:** maybe should use `.internal_address`?
- Partition definitions. Var `openhpc_slurm_partitions`. Default in common:all:openhpc is single 'compute' partition. **NB:** requires group "{{ openhpc_cluster_name }}_compute" in environment inventory. Could check groups during validation??
- If using `nfs`: Var `nfs_server`. Default in common:all:nfs is ``nfs_server_default`` -> "{{ hostvars[groups['control'] | first ].internal_address }}".




