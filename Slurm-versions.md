Slurm compatibility between versions is complex and defined [here](https://slurm.schedmd.com/upgrades.html#release_cycle). For the appliance this is important for two cases:
1. All upgrades must have a slurmdbd capable of reading/upgrading the database written by pre-upgrade daemon.
2. Upgrades using slurm-controlled rebuilds have a point where the slurmctld and slurmd login nodes have been upgraded, but slurmd compute nodes have not been.

This page attempts to show the *backwards* compatibility in terms of appliance versions.

## Rocky Linux 8
```
Appliance           Slurm      Compatible Slurm      Compatible appliances
-----------------   --------   -------------------   ------------------------------
v2.25.0 - current   25.05.9    24.11, 24.05, 23.11   v1.161 - current
v2.20 - v2.24.0     25.05.8    24.11, 24.05, 23.11   v1.161 - current
v1.161 - v2.19      23.11.11   23.02, 22.05          TBD
```

## Rocky Linux 9
```
Appliance           Slurm      Compatible Slurm      Compatible appliances
-----------------   --------   -------------------   ------------------------------
v2.25.0 - current   25.11.8    25.05, 24.11, 24.05   v1.161 - current
v2.20 - v2.24.0     25.11.4    25.05, 24.11, 24.05   v1.161 - current
v1.161 - v2.19      24.11.5    24.05, 23.11, 23.02   v1.161 - ?
? - v1.156 - ?      23.11.10   23.02, 22.05          ?
```
