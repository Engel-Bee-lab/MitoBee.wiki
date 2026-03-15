To run mitobee on HPC

Job script (SLURM format) provided in `mitobee.sh` file in repository. Update the account, job specs for your cluster.

- Also note the `--profile slurm` in the command requires a file `~/.config/snakemake/slurm/config.yaml` in your HPC $HOME. \
  If this file doesn't exist, create the file and add

```
    executor: slurm
    jobs: 100 #update this accordingly if the number of jobs per user is smaller on your cluster

    default-resources:
      slurm_account: <slurm account> #ignore if this not required in your cluster
      slurm_partition: cpu
      mem_mb: 100000
      runtime: 100

    latency-wait: 120
    restart-times: 2
    rerun-incomplete: true
    printshellcmds: true
    use-conda: true
    keep-going: true
```
