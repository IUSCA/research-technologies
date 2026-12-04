---
name: submitting-hpc-jobs
description: Submit, monitor, and cancel Slurm jobs on IU's Quartz and Big Red 200 supercomputers. Covers the Slurm Account Name from RT Projects, partitions including the GPU partitions, a batch script skeleton, interactive jobs, job arrays and PCP, job chains with dependencies and failure email instead of a login-node watcher, Lmod modules, Python and Apptainer, where job data should live, and the limits that kill jobs. Use when writing or debugging an sbatch script, choosing a partition, or working out why an IU job did not run.
---

# Submitting HPC jobs at IU

Verified 2026-10-01 against the IU Knowledge Base (KB). Each claim names its
KB article; links are in Sources at the end.

Quartz and Big Red 200 both use Slurm and Lmod (KB0023298, KB0023985,
KB0026317). The commands below work on both unless a section says otherwise.
Check data classification first: Big Red 200 is not cleared for PHI
(KB0026317). See the `iu-research-computing-map` skill.

## Three things must be true before a job runs

A job runs only when all three hold (KB0025948):

1. You have an account on that system.
2. You are a member of an RT Project.
3. You are added to that project's allocation for that system.

Every job must name the allocation's Slurm Account Name with `-A`
(KB0024132, KB0023298). Find it on the RT Projects home page under
"Submitting Slurm Jobs with your Project's Account" (KB0023298). See the
`requesting-accounts-and-allocations` skill to get one.

## Log in

```bash
ssh <username>@quartz.uits.iu.edu
ssh <username>@bigred200.uits.iu.edu
```

Login needs your IU passphrase and Duo (KB0025948). SSH keys need the signed
"SSH public key authentication to HPS systems" agreement (KB0023985). Idle SSH
sessions close after 60 minutes (KB0023985).

Do not compute on login nodes. Processes there are killed after 20 minutes of
CPU time, without warning (KB0022436). **Practice:** `nohup`, `screen`, `tmux`,
and `disown` do not change this; the limit counts CPU time, not the session.
Use a batch job, an interactive job, or Research Desktop.

**Practice:** do not leave a script running on a login node to watch your
jobs and email you. A login node is shared, and it can fill its disk, reboot,
or end your process. The watcher then stops without telling you, which is the
moment you needed it. Let Slurm do the watching; see "Job chains and failure
email".

## Batch job skeleton

This is the serial-job example from KB0023298, with the account added.

```bash
#!/bin/bash
#SBATCH -J job_name
#SBATCH -p general
#SBATCH -o filename_%j.txt
#SBATCH -e filename_%j.err
#SBATCH --mail-type=ALL
#SBATCH --mail-user=<user>@iu.edu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --time=02:00:00
#SBATCH --mem=16G
#SBATCH -A slurm-account-name

module load modulename
srun ./my_program my_program_arguments
```

`%j` becomes the job ID (KB0023298). `--mail-type=ALL` sends a resource
summary when the job ends, which helps size `--mem` (KB0022436).

A job starts in the directory it was submitted from. Submitted from home, it
reads and writes home; see "Where job data goes". Add
`#SBATCH --chdir=/N/scratch/<username>/<job>` to the skeleton, or `cd` there
before `sbatch`. Relative `-o` and `-e` paths then land there too.
**Observed 2026-10-02** on Quartz: `sbatch --help` lists `-D, --chdir`.

A minimal runnable script is in
[scripts/quartz-minimal.sbatch](scripts/quartz-minimal.sbatch). Its directives
match KB0023298. It has not been run as written.
To record which code version a job ran, see `versioning-research-code`.
Run it once and record the result as Observed.

Submit it and note the job ID:

```bash
sbatch quartz-minimal.sbatch
```

### Parallel options

- For threads on one node, add `--cpus-per-task=N` and set
  `OMP_NUM_THREADS` to the same N (KB0023298).
- For MPI across nodes, set `--nodes` and `--ntasks-per-node`. Request more
  than one node only if the program communicates across nodes (KB0023298).
- Use `--begin=YYYY-MM-DDTHH:MM:SS` to defer a job (KB0023298).
- Use `--no-requeue` for a job that must not restart after an interruption
  (KB0023298).

### Job chains and failure email

To run steps in order and hear when one fails, submit each step with a
dependency on the one before. Put `#SBATCH --mail-type=FAIL` in each step's
script, or `END,FAIL` in the last. Slurm sends the mail itself (KB0023298),
so nothing has to keep running on a login node.

```bash
a=$(sbatch --parsable step1.sbatch)
b=$(sbatch --parsable --dependency=afterok:$a --kill-on-invalid-dep=yes step2.sbatch)
c=$(sbatch --parsable --dependency=afterok:$b --kill-on-invalid-dep=yes step3.sbatch)
```

- `--parsable` prints only the job ID. **External:** Slurm `sbatch` manual.
- `afterok` starts a step only if the one before exited with code 0.
  `afternotok` starts a job only if it failed, which suits a cleanup or
  summary job. **External:** Slurm `sbatch` manual.
- Without `--kill-on-invalid-dep=yes`, a step whose earlier step failed stays
  pending forever with reason `DependencyNeverSatisfied`. With it, Slurm
  cancels the step. **Observed 2026-11-05** on Quartz with `sacct` after a
  test chain whose first job exited 1: the `afterok` job without the flag
  stayed `PENDING`, the one with it was `CANCELLED`, and the `afternotok`
  job `COMPLETED`.

## Partitions

The system is the judge of its own partitions and limits. Before choosing a
partition, run [scripts/describe-cluster.sh](scripts/describe-cluster.sh) on
a login node:

```bash
ssh <username>@quartz.uits.iu.edu 'bash -s' < scripts/describe-cluster.sh
```

It prints each partition's time limit, node count, CPUs, memory, and GPUs. It
also prints partition limits, QOS limits, and the largest job array allowed.
It is light work and safe on a login node. Its output outranks the tables
below and the KB. Each system shows different partitions (KB0023298).

The KB names these partitions:

| System | Partition | Purpose | Source |
| --- | --- | --- | --- |
| Quartz | `general` | Default CPU partition. Sample output shows a 4-day limit. | KB0023298 |
| Quartz | `debug` | Short test jobs. Sample output shows a 4-hour limit. | KB0023298 |
| Quartz | `interactive` | Interactive jobs, including from RED | KB0025672, KB0023170 |
| Quartz | `h100-debug` | Short GPU tests | KB0025672 |
| Quartz | `v100` | 24 nodes, 4 V100 each | KB0022436 |
| Quartz | `h100-single` | 50 nodes, 4 H100 each, a quarter node per job | KB0022436 |
| Quartz | `h100-multi` | 12 nodes, 4 H100 each | KB0022436 |
| Big Red 200 | `gpu` | 64 nodes, 4 A100 each. Sample output shows a 2-day limit. | KB0022436 |

The KB does not name Big Red 200's CPU partitions. Use the script's output.

**Observed 2026-10-22** on Quartz with `describe-cluster.sh`:

| Partition | Time limit | Nodes | Per node |
| --- | --- | --- | --- |
| `general` | 4 days | 88 | 128 CPUs, 512 GB |
| `debug` | 1 hour | 2 | 128 CPUs, 512 GB |
| `interactive` | 8 hours | 2 | 128 CPUs, 512 GB |
| `v100` | 2 days | 24 | 40 CPUs, 4 V100 |
| `h100-single` | 2 days | 50 | 96 CPUs, 4 H100 |
| `h100-multi` | 2 days | 12 | 96 CPUs, 4 H100 |
| `h100-debug` | 1 hour | 2 | 96 CPUs, 4 H100 |
| `h100-interactive` | 4 hours | 2 | 192 CPUs, 4 H100 |

- `debug` allows 1 hour, not the 4 hours in KB0023298's sample output. Its
  QOS allows one running job per user.
- `h100-interactive` is in no KB article. Its QOS allows one running job per
  user.
- `MaxArraySize` is 1000, so the largest array index is 999.

**Observed 2026-10-22** on Big Red 200 with `describe-cluster.sh`:

| Partition | Time limit | Nodes | Per node |
| --- | --- | --- | --- |
| `general` | 4 days | 638 | 128 CPUs, 256 GB |
| `debug` | 1 hour | 2 | 128 CPUs, 256 GB |
| `gpu` | 2 days | 62 | 64 CPUs, 512 GB, 4 GPUs |
| `gpu-debug` | 1 hour | 2 | 64 CPUs, 512 GB, 4 GPUs |
| `gpu-interactive` | 4 hours | 2 | 64 CPUs, 512 GB, 4 GPUs |

- The cluster has 64 GPU nodes with 256 GPUs, matching KB0026317. The `gpu`
  partition holds 62 of them, not the 64 in KB0022436.
- Slurm names the GPUs only `gpu`, with no type. Request them by count, as in
  `--gpus-per-node 1`.
- `gpu-debug` and `gpu-interactive` are in no KB article. The
  `gpu-interactive` QOS allows one node and one job per user.
- `MaxArraySize` is 1000, as on Quartz.

The Quartz partitions `gpu` and `hopper` were renamed on 2026-08-09. Jobs
naming the old partitions are rejected (KB0022436).

The KB's own command for per-job and per-user limits also works (KB0023298):

```bash
sacctmgr show qos allocated format=Name%15,MaxTres%20,MaxSubmitPU
```

## GPU jobs

Add three things to a GPU job (KB0022436):

- `-p` with a GPU partition name.
- `--gpus-per-node`, up to 4.
- `-A` with your Slurm Account Name.

```bash
# One H100 on Quartz, interactive
srun -p h100-single -A slurm-account-name --gpus-per-node h100:1 --pty bash

# One A100 on Big Red 200, interactive
srun -p gpu -A slurm-account-name --gpus-per-node 1 --pty bash
```

The `python/gpu` modules bundle TensorFlow, Torch, scikit-learn, and similar
tools (KB0022436). List them with `module spider python/gpu`.

## Interactive jobs

Use `srun --pty` for a shell on a compute node (KB0023298):

```bash
srun -p general -A slurm-account-name --time=01:00:00 --pty bash
srun -p debug -A slurm-account-name --time=01:00:00 --pty bash
```

Add `--x11` for graphical programs (KB0023298). Type `exit` to release the
node.

A shell from `srun --pty` cannot run further `srun` steps. Use `salloc`
instead when you need several steps (KB0023298):

```bash
salloc -A slurm-account-name --nodes=1 --ntasks-per-node=24 --time=2:00:00 --mem=128G
srun -n 24 python my_program.py
exit
```

From RED, the Interactive Job icon starts a 4-hour, 8-core, 32 GB job on a
Quartz compute node (KB0023170).

## Many small jobs: arrays and PCP

The KB mentions job arrays only as an alternative to PCP (KB0023513). It does
not document IU-specific array limits. Standard Slurm syntax is
`#SBATCH --array=1-100` with `$SLURM_ARRAY_TASK_ID` in the script. The
largest index allowed is one less than `MaxArraySize`, which
`describe-cluster.sh` prints. Per-user job limits in its QOS table also cap
how many array tasks run at once.

PCP runs a list of serial commands across the cores of one job (KB0023513).
Load it with `module load pcp`. Put one command per line in a text file. It
suits parameter sweeps and Monte Carlo runs. It can use cores more
efficiently than many separate jobs (KB0023513).

## Monitor and cancel

| Task | Command | Source |
| --- | --- | --- |
| Your jobs | `squeue -u <username>` | KB0023298 |
| Your pending jobs in a partition | `squeue -u <username> -p general -t PENDING` | KB0023298 |
| One job, all fields | `squeue -j <jobid> -o %all` | KB0023298 |
| Cancel one job | `scancel <jobid>` | KB0023298 |
| Cancel by name (a person's command, not an agent's) | `scancel -n <job_name>` | KB0023298 |
| Cancel all your jobs (a person's command, not an agent's) | `scancel -u <username>` | KB0023298 |
| Partitions and limits | `sinfo`, or `sinfo -No "%10P %8N %4c %7m %10l %.6t"` | KB0023298 |
| Estimated start of pending jobs | `squeue -u <username> --start` | Observed 2026-10-02, Quartz |
| Your fair share on each account | `sshare -U` | Observed 2026-10-02, Quartz |
| Working directory of your jobs | `squeue -u <username> -o "%.10i %Z"` | Observed 2026-10-02, Quartz |

**Practice:** an agent cancels only jobs it submitted, one job ID at a
time. The person's account also runs jobs they submitted by hand and jobs from
other agent sessions, and Slurm cannot tell these apart. `scancel -u` cancels
all of them. `scancel -n` matches every job with that name, and scripts often
reuse a fixed name. So:

- Record each job ID when submitting, from `sbatch --parsable` as in "Job
  chains and failure email", with the cluster. Quartz and Big Red 200 number
  jobs separately.
- Keep the IDs where a later session can find them, such as the plan from the
  `planning-research-computing-work` skill. `squeue` cannot say which jobs an
  agent started.
- Before cancelling, check the ID with `squeue -j <jobid>` and confirm its
  name and submit time match the job you mean.
- For any other job, and for `scancel -u` or `-n`, show the person the
  command and let them decide.

**Practice:** Slurm uses fair share, so heavy recent use on an account lowers
the priority of its next jobs. A priority boost that HPS grants is used with
`--qos=<name>`. `sshare -U` shows where you stand.

## Software: modules, Python, containers

- `module avail` lists what can load now. `module spider <word>` searches
  every module (KB0023985).
- Load a Python module before running Python. The operating system's own
  Python is not supported (KB0024539).
- You may install software in your home directory or Slate space. Only you can
  use it there. A package installed in Slate-Project space is usable by the
  whole project (KB0022486).
- A faculty member or PI requests shared software with an HPC Software
  Request. Students' advisors request it for them (KB0022486).
- Apptainer runs containers on both systems: `module load apptainer`
  (KB0025214). Ask RADL first whether the application can be installed
  natively (KB0025214).

## Where job data goes

Never run a job's I/O in the home directory. The KB says home is not
"capable of handling data-intensive computational I/O from parallel compute
jobs". Use Slate, Slate-Project, or Slate-Scratch (KB0025028).

**Practice:** this is the most common mistake on the clusters, and it hurts
everyone. Home is the file system every login reads. Heavy job I/O there
makes logins, shells, and `module` commands slow for all users. **Observed
2026-10-02** on Quartz: `squeue -h -o "%Z"` showed 11 of 2,340 jobs with a
working directory under `/N/u/`.

Before submitting, check that the job's directory and paths are not under
`/N/u/`. After submitting, `squeue -u <username> -o "%.10i %Z"` shows each
job's working directory.

- **Job input, intermediates, and output:** Slate-Scratch,
  `/N/scratch/<user>`. It is purged after 30 days without access and is not
  backed up (KB0022439).
- **Data a group shares across jobs:** Slate-Project (KB0022586).
- **Node-local temporary files:** Quartz nodes have 1.7 TB of `/tmp`, deleted
  after 10 days (KB0022439). Use it inside jobs.
- **Big Red 200 `/tmp` is memory, not disk.** **Observed 2026-12-02** on a
  Big Red 200 compute node in the `debug` partition with `df -h /tmp` and
  `echo $TMPDIR` inside a batch job: the job started with `TMPDIR=/tmp`, and
  `/tmp` is a 126 GB `tmpfs`, which is held in memory.
  Tools that honor `TMPDIR` (sort, samtools, many genomics pipelines) then
  write their temporary files into RAM, and several jobs packed on one node
  share it. For tools with large temporary files, set
  `TMPDIR=/N/scratch/<user>/tmp/$SLURM_JOB_ID` (create it first) in the
  batch script, and remove it at the end of the job.
- **Large temporary files from tools on a login node:** **Practice:** set
  `TMPDIR=/N/scratch/<user>/tmp` (create it first) for tools that write big
  temporary files, such as R, pip, or conda. Every user on a login node
  shares its `/` and `/tmp`, and they can fill up. Slate-Scratch is Lustre,
  so do not send floods of tiny files there; see "Lustre good practice" in
  `storing-and-moving-research-data`. **Observed 2026-11-05** on one Quartz
  login node with `df -h / /tmp`: `/` was 252 GB and `/tmp` a separate 1.7
  TB disk. Login nodes are not all built alike, so check the one you are on.
- **Scripts, configuration, and source code:** home is fine. It is small and
  slow for data (KB0022439).

Copy results somewhere persistent at the end of the job script. The
`storing-and-moving-research-data` skill covers Slate, Slate-Project, the
SDA, quotas, transfers, and PHI handling. Check quotas with `quota`, after
`module load quota` if needed (KB0023985).

## Common causes of failure

Each row names a KB rule. The KB does not quote Slurm's error text, so match
on the cause, not the message.

| Symptom | Likely cause | Source |
| --- | --- | --- |
| Job rejected for an unknown partition | Old Quartz names `gpu` or `hopper` | KB0022436 |
| Job rejected or never eligible | Missing or wrong `-A`, or you are not on the allocation | KB0025948, KB0024132 |
| All jobs stopped working in July | The RT Project was not renewed; Slurm accounts deactivate after the renewal window | KB0024132 |
| A process on the login node vanished | It exceeded 20 minutes of CPU time | KB0022436 |
| "No space left on device" on a login node, outside your own space | That node's `/` or `/tmp` is full. Check with `df -h / /tmp`. Report it to HPS with the host name from `hostname`, and set `TMPDIR` to scratch meanwhile | Practice |
| A job pending with reason `DependencyNeverSatisfied` | An earlier job in its chain failed or was cancelled. Cancel it if you submitted the chain, otherwise tell the person. Submit with `--kill-on-invalid-dep=yes` next time | Observed 2026-11-05, Quartz |
| A RED process vanished | The session exceeded 100 GB of RAM | KB0023170 |
| SSH session dropped | Idle for 60 minutes | KB0023985 |
| Files missing from scratch | Not accessed for 30 days, or the file system passed 80% full | KB0022439, KB0025317 |
| Everything down on a Sunday | Monthly maintenance, second Sunday, 7am to 7pm | KB0023985 |
| SDA unreachable on a Sunday morning | Weekly SDA maintenance, 7am to 10am | KB0024406 |
| Account disabled | Not used for six months | KB0022486 |
| Logins and shells slow for everyone | Jobs doing heavy I/O in home directories | KB0025028; Practice |

## Keep this file current

Run `scripts/describe-cluster.sh` on each system whenever you can log in.
Record any partition or limit that differs from this file as Observed, with
the date and host. Re-read
KB0023298 and KB0022436 before changing the skeleton or the GPU section. Add
real Slurm error text to the failure table once you have seen it, and say it
was observed rather than read in the KB.

If a session finds this file wrong or missing something, offer to report it
at `https://github.com/IUSCA/research-technologies/issues/new/choose`; see
`reporting-a-skill-problem`.

## Sources

All IU KB articles, read 2026-10-01. URL form:
`https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=<number>`.

- [KB0022436](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0022436) Run GPU-accelerated jobs on Quartz or Big Red 200 at IU
- [KB0022439](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0022439) Available access to allocated and short-term storage capacity on IU's research systems
- [KB0022478](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0022478) Secure research data containing HIPAA-regulated PHI on high performance file systems at IU
- [KB0022486](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0022486) Policies regarding UITS research systems
- [KB0022586](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0022586) About Slate-Project high performance project space at IU (read 2026-10-02)
- [KB0023170](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0023170) Research Desktop (RED) usage policies and interface features
- [KB0023298](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0023298) Use Slurm to submit and manage jobs on IU's research computing systems
- [KB0023513](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0023513) Use PCP to bundle multiple serial jobs to run in parallel on IU research supercomputers
- [KB0023985](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0023985) About Quartz at IU
- [KB0024132](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0024132) Use RT Projects to request and manage access to specialized Research Technologies resources
- [KB0024406](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0024406) About the Scholarly Data Archive (SDA) at Indiana University
- [KB0024539](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0024539) Use Python on IU research supercomputers
- [KB0025028](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0025028) About home directory space on IU research supercomputers (read 2026-10-02)
- [KB0025214](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0025214) Use Apptainer on Quartz or Big Red 200 at IU
- [KB0025317](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0025317) Slate-Scratch high performance file system: Terms of service
- [KB0025672](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0025672) Use Jupyter Notebook on Quartz
- [KB0025948](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0025948) Get started on IU research HPC and storage systems
- [KB0026317](https://servicenow.iu.edu/kb?id=kb_article_view&sysparm_article=KB0026317) About Big Red 200 at IU

External: [Slurm `sbatch` manual](https://slurm.schedmd.com/sbatch.html), read 2026-11-05. Quartz ran Slurm 25.11.8 that day.
