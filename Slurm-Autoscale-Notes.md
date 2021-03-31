Steps/prerequisites:
- Add new nodes in `CLOUD` state rather than `UNKNOWN`
- Mark some nodes as SuspendExcNodes
- Set all the slurm.conf parameters (SuspendTime, SuspendTimeout, SuspendProgram, ResumeProgram, ResumeTimeout, SlurmctldParameters=cloud_dns,idle_on_node_suspend,<others>
(see https://github.com/stackhpc/ansible-role-openhpc/pull/new/feature/params)
- Probably, set logging: SlurmdLogFile, SlurmctldLogFile to /var/log/slurm{d,ctld}.log
- Work out how to transfer info on the correct image/flavor/network
- Add suspend/resume programs
- Add tests

