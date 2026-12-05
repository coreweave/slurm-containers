# Slurm Patches

This file explains the patches in this directory, why they exist, and reasons why they are not
likely to be added to the upstream code.

As noted in the top-level slurm-containers README, the patches are released
under the same terms as the parent source files of SLURM, and the specific
licenses of each of those files should be consulted by users who require
validation, as they may be GPL-2.0-or-later, Apache 2.0 or various BSD-style
licenses.

## Table of Contents

- [Slurm Patches](#slurm-patches)
  - [Table of Contents](#table-of-contents)
  - [0001-max-server-threads](#0001-max-server-threads)
  - [0002-agent-thread](#0002-agent-thread)
  - [0004-rest-get-node-default-flags](#0004-rest-get-node-default-flags)
  - [0005-allow-persistent-none](#0005-allow-persistent-none)
  - [0007-cgroup-v2](#0007-cgroup-v2)
  - [0008-job-skip-ids](#0008-job-skip-ids)
  - [0016-scontrol-dashboards](#0016-scontrol-dashboards)
  - [0019-empty-pids-retry](#0019-empty-pids-retry)
  - [0020-empty-topology](#0020-empty-topology)
  - [0023-fail-bad-constraints.patch](#0023-fail-bad-constraintspatch)
  - [0024-fix-mem-spec-limit.patch](#0024-fix-mem-spec-limitpatch)
  - [0028-refresh-batch-job-from-batch-host.patch](#0028-refresh-batch-job-from-batch-hostpatch)
  - [0031-topology-rank-name-order.patch](#0031-topology-rank-name-orderpatch)
  - [0035-node-list-topology-rank.patch](#0035-node-list-topology-rankpatch)
  - [0037-tree-leaf-switch-name-order.patch](#0037-tree-leaf-switch-name-orderpatch)
  - [0038-step-node-topology-rank.patch](#0038-step-node-topology-rankpatch)
  - [0039-job-node-list-bitmap-order.patch](#0039-job-node-list-bitmap-orderpatch)

### 0001-max-server-threads

This patch increases the maximum number of server threads allowed in `slurmctld`. The value here is
roughly equivalent to the maximum number of nodes in a cluster. This increase prevents artificial
bottlenecks on threads when handling communication for nodes. Initially, dynamic nodes in Slurm did
not support fan-out, so all communications were directly from the controller. When handling large
jobs with many start/end operations, the messages could get stuck waiting for threads. This
bottleneck artificially limits and, in many cases, times out communications with the controller.
CoreWeave observed this bottleneck as cluster sizes reached 500 to 1000 nodes. We have observed that
setting the maximum number of server threads near or greater than the maximum number of nodes
prevents this bottleneck.

When we discussed this with the upstream maintainers, the communication we received indicated that
we could test this setting, but the upstream code has no plan to adjust the value. The upstream
solution is to use fan-out. Although fan-out is now available with dynamic nodes, we have
experienced issues with this option. We prefer to increase the maximum number of server threads as a
solution.

### 0002-agent-thread

This patch also increases the maximum threads available to process messages, with a slightly
different effect than the `0001-max-server-threads` patch. This patch addresses the same
bottlenecking behavior and communication timeouts we observed in large clusters. Like the prior
patch, the upstream maintainers are not considering changing this value, and prefer reducing the
controller load with fan-out.

### 0004-rest-get-node-default-flags

This patch is a workaround for a bug in `slurmctld` that causes the controller to crash with a
memory access error. We have
[a bug tracking this issue](https://support.schedmd.com/show_bug.cgi?id=20543) in the upstream
project.

Initially, we made a patch to `slurmctld`. That patch was invasive, so we elected to handle the
issue differently by not requesting details when accessing node information with `slurmrestd`.
However, we encountered [another bug](https://support.schedmd.com/show_bug.cgi?id=20559) with
`slurmrestd` with that approach.

This patch is a fast way to fix the second bug that works for our use case because we never need to
set the `SHOW_DETAILS` flag on the request. If we stop using the REST API for our integration with
SUNK or the upstream project corrects one of the two existing bugs, then this patch is no longer
necessary.

### 0005-allow-persistent-none

This patch allows `slurmctld` to make persistent connections, except for the special cases of
federation and accounting. Those two cases have behaviors that aren't desirable for a generic,
persistent RPC connection.

This patch treats the initialization of `PERSIST_TYPE_NONE` persistent connections the same as
`PERSIST_TYPE_ACCT_UPDATE`. This behavior allows us to use persistent RPC connections with our
client library instead of making new connections for each message and should be more efficient.
We have not submitted this to the upstream project because their current stance is not to address
the various other bugs we have reported and because this is considered a feature request, not a bug.

### 0007-cgroup-v2

This patch bypasses an issue with the Slurm cgroup/v2 plugin in which processes are incorrectly
reassigned to a new cgroup multiple times. When `slurmd` starts, the plugin creates a subdirectory
and moves the `slurmd` process into it to avoid interfering with other processes. This is part of an
effort to avoid issues when using a false cgroup root, but may occur more than once, leading to
`slurmd` failures. This modification ensures that this only occurs when `slurmd` starts for the
first time.

### 0008-job-skip-ids

This patch allows the user to enter job ids in an environment variable `SLURM_JOB_SKIP_IDS` on the
slurm chart. The ids provided will skip job processing from Slurm. This is useful when a job id
becomes corrupted. When Slurm has a corrupted job id, it will fail to process the job and lock up.
This will cause no new jobs to be able to processed or started. Skipping these jobs breaks the loop
and allows Slurm to continue to process jobs.

If upstream was to correct the root cause of why job ids become corrupted or handle corrupted job
ids gracefully then this patch would no longer be required.

### 0016-scontrol-dashboards

This patch adds node and job Grafana dashboard URLs to the outputs of `scontrol show node` and
`scontrol show job`. It also prints the job dashboard URL in interactive srun sessions, slurmd logs,
and sbatch log files when a job launches or terminates. The base URLs for this can be configured in
the `slurm.conf` keys `SUNKNodeDashboardURL` and `SUNKJobDashboardURL`.

### 0019-empty-pids-retry

This patch changes the `_empty_pids()` function of the cgroup/v2 plugin to retry PID migration and
the enabling of subtree controllers on failure. This gets around a known issue caused by PIDs
entering the top-level cgroup during migration, resulting in failures to enable controllers in that
location due to the [no internal process constraint].

This patch will still be required as of [5a1c0174] because the race condition still exists in
`_empty_pids()`.

The race condition is described in the [source code].

[5a1c0174]: https://github.com/SchedMD/slurm/commit/5a1c017420123f0978a559788723749be043e2c8
[source code]: https://github.com/SchedMD/slurm/blob/slurm-24-11-5-1/src/plugins/cgroup/v2/cgroup_v2.c#L1387-L1394
[no internal process constraint]: https://docs.kernel.org/admin-guide/cgroup-v2.html#no-internal-process-constraint

### 0020-empty-topology

When topology.conf is empty or contains no switch/block definitions, Slurm crashes with a SEGFAULT
when interacting with the topology (node registration, node deletion, etc). The root cause was that
the topology plugins allocated a context but freed it on validation failure, leaving plugin_ctx as
NULL, which was then dereferenced in subsequent operations. The fix ensures that an empty but valid
context (with switch_count=0 or block_count=0) is retained instead of being freed and set to NULL.

As of Slurm 25.11, upstream addresses the same SEGFAULT by calling `fatal()` when no switches or
blocks are configured, meaning slurmctld refuses to start at all on an empty topology.conf. Since
SUNK generates topology.conf dynamically and an empty file is a legitimate state (e.g. a cluster
with no nodes yet), this patch now also reverts that `fatal()` back to an `error()` while keeping
the empty context. Several 25.11 code paths dereference plugin_ctx unconditionally and then check
switch_count/block_count themselves, so retaining the empty context matches upstream's own
assumptions.

This patch can be removed if upstream handles an empty topology.conf gracefully without
terminating the daemon.

### 0023-fail-bad-constraints.patch

In SLURM when a job fails due to not being able to meet the segment size requirements, the reason is `FAIL_BAD_CONSTRAINTS`. When a job is in this state, it is set to priority = 0, which is a held state. The scheduler will skip evaluating the job on future runs.

This patch is to change it so that jobs that fail for unmet segment size requirements to not hold the job. So that if there are topology changes to the cluster, that can satisfy the job requirements, the job can still schedule. This will set the job reason to `Reason=Resources` instead of `Reason=BadConstraints`.

### 0024-fix-mem-spec-limit.patch

Root cause: _spec_override() computes MemSpecLimit as physical memory
minus the memory limit detected from the slurmd cgroup. If the detected
cgroup limit is equal to or greater than physical memory, that unsigned
subtraction underflows and produces a huge MemSpecLimit value instead of
representing "no reserved system memory".

This could happen when slurmd runs inside a container with privileged=true.
Slurmd will read the entire host memory as the memory constraint, which is typically
greater than the RealMemory value, which is the Pod memory request/limit.

Fix: Preserve the existing calculation when physical memory is greater
than the detected limit, and otherwise clamp MemSpecLimit to 0.

### 0028-refresh-batch-job-from-batch-host.patch

`slurmctld` ends a batch job as missing, with `not found BatchStartTime after startup`, when its
batch host registers and the job has not been marked as seen for longer than `BatchStartTimeout`.
It only marks the job as seen when the job's lowest-index node registers. Upstream 26.05 picks that
node as the batch host unless the job asks for batch features, so the two tests normally agree.

With `0035-node-list-topology-rank` the batch host is the job's lowest ranked node, which is often
a different node. A healthy batch job is then requeued, or failed if it cannot be requeued, the
next time its batch host registers on its own, for example after `slurmd` restarts.

This patch marks the job as seen using the same test as the purge: the registering node is the
job's `batch_host`, looked up by name.

This is not an upstream change. Slurm 26.11 picks the batch host by rank and still marks the job
as seen from its lowest-index node, so keep this patch on 26.11 unless upstream has changed that.

### 0031-topology-rank-name-order.patch

Slurm 26.05 numbers a step's tasks from a per job topology rank, which groups a job's nodes by block
(`topology/block`) or leaf switch (`topology/tree`). Inside a block or switch the nodes keep their
node table order, and dynamic nodes are in the table in the order they registered.

This patch orders the nodes inside each block or switch by name. It is a backport of three upstream
commits that are in Slurm 26.11 (`695f6178b8`, `5d17f22c37`, `983186805d`) and can be removed when
the image moves to 26.11.

`topology/flat` is not changed. It orders tasks by name only when `alpha_step_rank: true` is set on
the flat entry in `topology.yaml`.

### 0035-node-list-topology-rank.patch

Slurm 26.05 numbers a step's tasks in topology rank order, but the job's node list and its batch
host still follow the node table. A script that takes the first host of `SLURM_JOB_NODELIST` as its
head node, or assumes the batch script runs where task 0 does, can then pick a different node from
the one task 0 runs on.

This patch gives the job's node list and CPU counts to the batch script, `salloc` and `srun` in
rank order (`SLURM_JOB_NODELIST`, `SLURM_NODELIST`, `SLURM_JOB_CPUS_PER_NODE`,
`SLURM_TASKS_PER_NODE`), and picks the lowest ranked node as the batch host. The first listed host,
the batch host and the node of task 0 are then the same node. Output from `scontrol`, `squeue` and
`sacct` is unchanged, and so are the saved state and the RPC formats.

It is a backport of 19 upstream commits that are in Slurm 26.11, in this order:

- The part of the topology distribution work that orders what a job is told about its nodes:
  `c10a16caa1`, `a95a4a9492`, `4a622c17df`, `2a05495baf`, `42e6a7f969`, `5e55792907`, `8c7c00b795`,
  `843cb9fb76`, `a26169d97c`, `d20bcba679`, `8dc5f10e0c`, `37e6f23ef2`, `13d4c9fb7c`, `c1cae14dd9`.
- The batch host choice: `1313c89f4a`, `4509468dcd`, `9d38e8e130`, `6baf143dda`.
- The task counts in `SLURM_TASKS_PER_NODE`: `b55483a1cf`.

One is modified: `b55483a1cf` takes the node order from a function that upstream added with its
arbitrary distribution changes, which are not backported. Here it reads the job's rank order
directly, and a job with an arbitrary distribution has its task counts worked out as before.

One change is in `slurmd`: the GRES environment of a prolog run from the batch launch. It is only
reached when `PrologFlags` has no `Alloc`.

It needs `0028-refresh-batch-job-from-batch-host`. Remove this patch when upgrading to Slurm 26.11.

### 0037-tree-leaf-switch-name-order.patch

`topology/tree` ranks a job's nodes by leaf switch, numbering the leaf switches by their position in
`slurmctld`'s switch table. That table is filled in the order the switches are first met while
walking the node table, so with dynamic nodes the same topology can number its leaf switches
differently after a `slurmctld` restart.

Slurm 26.05 saves each job's ranks with the job, so a running job keeps the order it started with.
A job started after such a restart can still get its node list, task numbering and batch host in a
different leaf switch order from a job that ran on the same nodes before it.

This patch ranks the leaf switches by name, so a job's order depends only on the topology. The
order `scontrol show topology` lists switches in is unchanged.

This is not an upstream change, and Slurm 26.11 numbers leaf switches the same way as 26.05.

### 0038-step-node-topology-rank.patch

With the patches above, a job's node list, batch host and task numbering follow the topology rank,
but each step's own node list still follows the node table. `SLURM_NODEID`,
`SLURM_STEP_NODELIST`, `SLURM_STEP_TASKS_PER_NODE` and, inside a step, `SLURM_TASKS_PER_NODE` then
disagree with the job's node list: the node with `SLURM_NODEID=0` is not always the first host of
`SLURM_JOB_NODELIST` or the node running task 0. Launchers that take a node rank from
`SLURM_NODEID`, such as `torchrun --node_rank`, hang.

Slurm 26.05 also applies the rank to the block task distribution only, with a layout function of
its own that does not pack nodes: `srun -m pack` and `SelectTypeParameters=CR_PACK_NODES` have no
effect on how many tasks each node gets. A step with a cyclic distribution numbers its tasks in
node table order.

This patch builds each step's node list in rank order before the tasks are laid out, so the step's
variables agree with the job's. The task layout code no longer sorts, and the rank specific block
layout is removed: block, cyclic and plane distributions and pack nodes all follow the order of the
list they are given, as in Slurm 26.11.

It is a backport from Slurm 26.11, in this order: `5afec90d1c`, `8ae05038c5`, `b27aadc980`,
`bcc4115569`, `e1385e0660`, `d82e28200d`, `11d2ab922b`, `af074f66b8`, `2cc98315fc`, part of
`c7eeeafbe1`, `d729082401`, `8dcc29b5ae`, `4f991b67ff`, `410368ef78`, `34cba7b92e`, `141fd3c79e`
and `509ef41450`, with a unit test of ours for the layout. What differs from upstream:

- From `c7eeeafbe1` only the helper that walks a step's nodes in the step's own order is taken. It
  is needed so that a step with an arbitrary distribution pairs its per-node counts with the right
  nodes. The change to how an arbitrary distribution orders its nodes is not taken, so such a step
  keeps its node list sorted by name.
- `509ef41450` is required with dynamic nodes: without it, tearing down a step whose node has been
  deleted reads a bad index.

No RPC or state format changes. What changes is the order of the step's node list and of the
per-node arrays saved and sent with it, and every reader finds its position by name in that list:

- For steps created by `slurmctld`, `slurmd`, `slurmstepd` and `srun` need no change, so the
  variables follow the rank as soon as `slurmctld` runs this patch.
- Steps created by a `slurmstepd` step manager are built by the same code inside `slurmstepd`,
  which receives the job's ranks. They follow the rank once the node's `slurmstepd` has this patch.
  Until then they behave as in unpatched 26.05. When a step manager job shrinks, the step manager
  now also drops the removed node from its copy of the job's resources (`2cc98315fc`).
- A step created before the patch keeps its own order until it ends.
- After a rollback to an image without this patch, a running step with different task counts per
  node has its CPUs and memory returned to the wrong nodes of its job.
- A step's node list in `sacct` is no longer sorted. `scontrol show step` and `squeue -s` sort it
  themselves and look the same as before.
- A step that would include a node with no free CPUs fails to start with an error. Before, that
  node was skipped silently.

Remove this patch when upgrading to Slurm 26.11.

### 0039-job-node-list-bitmap-order.patch

Slurm keeps a job's per-node data, such as the job's GRES in the prolog and epilog and the node
positions in its credential, in the order of the job's node list as it was built at allocation,
which is node table order. When a job loses a node (`scontrol update` to shrink it, or a node
failure with `--no-kill`) or is expanded, `slurmctld` rebuilt that list sorted by name, and so did
a `slurmstepd` step manager when its job shrank. With dynamic nodes the node table is not in name
order, so after such a change the per-node data could refer to the wrong node.

This patch rebuilds the list in node table order in those places. It is upstream commit
`e39b2f3a43` from Slurm 26.11, unmodified.

Remove this patch when upgrading to Slurm 26.11.
