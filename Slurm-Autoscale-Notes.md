Steps/prerequisites:
- Add new nodes in `CLOUD` state rather than `UNKNOWN`
- Mark some nodes as SuspendExcNodes
- Set all the slurm.conf parameters (SuspendTime, SuspendTimeout, SuspendProgram, ResumeProgram, ResumeTimeout, SlurmctldParameters=cloud_dns,idle_on_node_suspend,<others>
- Probably, set logging: SlurmdLogFile, SlurmctldLogFile to /var/log/slurm{d,ctld}.log
- Add suspend/resume programs
- Add tests

