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
  - [0006-allow-all-topology](#0006-allow-all-topology)
  - [0007-cgroup-v2](#0007-cgroup-v2)
  - [0008-job-skip-ids](#0008-job-skip-ids)
  - [0014-25.05-fix-xcpuinfo-core-count.patch](#0014-2505-fix-xcpuinfo-core-countpatch)
  - [0015-remove-gres-core-range-matches-sock.patch](#0015-remove-gres-core-range-matches-sockpatch)
  - [0016-scontrol-dashboards](#0016-scontrol-dashboards)
  - [0019-empty-pids-retry](#0019-empty-pids-retry)
  - [0020-empty-topology](#0020-empty-topology)
  - [0021-revert-remove-cg-limits.patch](#0021-revert-remove-cg-limitspatch)
  - [0022-move-persist-conn-shutdown.patch](#0022-move-persist-conn-shutdownpatch)
  - [0023-fail-bad-constraints.patch](#0023-fail-bad-constraintspatch)
  - [0024-fix-mem-spec-limit.patch](#0024-fix-mem-spec-limitpatch)
  - [0025-keep-multi-qos-on-reload.patch](#0025-keep-multi-qos-on-reloadpatch)
  - [0026-rebuild-priority-array-on-qos-change.patch](#0026-rebuild-priority-array-on-qos-changepatch)
  - [0027-backport-25087-acct-storage-shutdown-race.patch](#0027-backport-25087-acct-storage-shutdown-racepatch)
  - [0028-refresh-batch-job-from-batch-host.patch](#0028-refresh-batch-job-from-batch-hostpatch)
  - [0030-per-job-topology-rank.patch](#0030-per-job-topology-rankpatch)
  - [0031-topology-rank-name-order.patch](#0031-topology-rank-name-orderpatch)
  - [0032-derive-node-ranks.patch](#0032-derive-node-rankspatch)
  - [0035-node-list-topology-rank.patch](#0035-node-list-topology-rankpatch)
  - [0036-order-map-follows-derived-ranks.patch](#0036-order-map-follows-derived-rankspatch)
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

### 0006-allow-all-topology

This patch allows for both `topology/tree` and `topology/block` configuration to be present in the
topology configuration file `topology.conf`. This is done by updating the flags used in parsing the
file to ignore lines that do not match the expected contents for each of the topology plugins.
Without this patch when the topology plugins encounter a line that does not match their expected
format, `slurmctld` will exit with error
`something wrong with opening/reading /etc/slurm/topology.conf: Invalid argument`.

This is to allow generating information for both topology plugins in the `topology.conf` file by
SUNK without being conditional on which plugin is currently active. Validation that the expected
topology is loaded can still be done by `scontrol show topo`. Since the topology is generated it is
unlikely to have the type of formatting errors on lines that the prior behavior would catch.
Additionally, having a functional `slurmctld` even with "degradation" with respect to topology is
preferred over it being non-functional and taking the cluster down.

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

### 0014-25.05-fix-xcpuinfo-core-count.patch

This patch fixes a bug in the `xcpuinfo.xcpuinfo_get_cpuspec` function that incorrectly calculates the
number of cores on the machine - it misses the inclusion of sockets.
ref: [SchedMD 22797](https://support.schedmd.com/show_bug.cgi?id=22797)

### 0015-remove-gres-core-range-matches-sock.patch

This is reverting a change that was first introduced in the following commit:
[Slurm Commit](https://github.com/SchedMD/slurm/commit/b886b6e82fc5194e057488027a29d201c10846bb)

When we have the previous 0011-25.05-container-fixes patch applied, the newly constrained node will never
be allowed to join the cluster because the gres core range will never match the socket count.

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

This patch can be removed once it has been fixed upstream.

### 0021-revert-remove-cg-limits.patch

This patch reverts the following commit to allow SlurmdSpecOverride to work in cgroupv1 setups by
allowing the constraints detected by hwloc to persist.

[Slurm Commit](https://github.com/SchedMD/slurm/commit/e4c8a1755e5a58523f85da02a7a4ca6ed057a4a2)

### 0022-move-persist-conn-shutdown.patch

This fixes a race condition when using persistent connections
in `slurm_persist_conn_recv_server_fini` and `_service_connection`.
When a shutdown is signaled via reconfigure, there is a race between the call to
`pthread_detach` in `_service_connection` and `slurm_thread_join` in
`slurm_persist_conn_recv_server_fini`. This patch adds a guard around `pthread_detach`
to only run when we are not shutting down.

Notes from `pthead_detch` man
>       Once a thread has been detached, it can't be joined with
>       pthread_join(3) or be made joinable again.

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

### 0025-keep-multi-qos-on-reload.patch

Backport of SchedMD commit [49749a8b1b] (Ticket 23033), which lands on `master` and 26.05 (first
tagged in `slurm-26-05-4-1`) but was not backported to 25.05 or 25.11.

When `slurmctld` reloads a job from the state file after a restart or reconfigure, `_get_qos_info()`
rebuilds the job's QoS list from the multi-QoS request string and always selected the first entry of
the priority-sorted list. A running job submitted with multiple QoS could therefore be silently moved
to a different QoS than the one it was started under. The fix keeps the job's saved `qos_id` when it
is still part of the request list, and otherwise logs a message and falls back to the
highest-priority QoS. New submissions and job updates pass `qos_id == 0`, so their behavior is
unchanged.

This is the upstream form of the fix and applies cleanly to 25.05.9. Remove this patch when
upgrading to Slurm 26.05.

[49749a8b1b]: https://github.com/SchedMD/slurm/commit/49749a8b1b93bc85bdab28d3a4c7f1ecacb826eb

### 0026-rebuild-priority-array-on-qos-change.patch

Backport of SchedMD commit [d07dbd9cb9], included upstream starting with Slurm 26.05.6.

When a job's requested QoS list grows, its existing `priority_array` can be too small for priority
recalculation, causing an out-of-bounds write. The fix frees the array when the QoS list changes so
the priority plugin rebuilds it at the new size.

This is the upstream form of the fix and applies cleanly to 25.05.9. Remove this patch when
upgrading to Slurm 26.05.6 or later.

[d07dbd9cb9]: https://github.com/SchedMD/slurm/commit/d07dbd9cb986f335c423008e27dc2fdf819e9d78

### 0027-backport-25087-acct-storage-shutdown-race.patch

Backport of the full SchedMD fix for Ticket 25087 ([compare]), released in 25.11.7.

Since 25.05.8, [d6412acdbf2] (Ticket 25869) closes the accounting storage connection in
`_slurmctld_background()` before RPC threads are quiesced. On 25.05 this also unloads the
accounting_storage plugin, so a reconfigure (`SIGHUP`) can crash `slurmctld` with `SIGSEGV` while
RPC threads are still using it. The 25087 series reorders the shutdown so RPCs are drained before
the connection is closed, wakes in-flight writes to slurmdbd, and fixes the related persistent
connection and federation use-after-free races.

Remove this patch when upgrading to Slurm 25.11.7 or later.

[compare]: https://github.com/SchedMD/slurm/compare/5e080f0b3c6418c996a841bab0e12d4ba2d56195...3b7999f77e5fc464ec6d0ad479d2229597527a40

### 0028-refresh-batch-job-from-batch-host.patch

`slurmctld` ends a batch job as missing, with `not found BatchStartTime after startup`, when its
batch host registers and the job has not been marked as seen for longer than `BatchStartTimeout`.
It only marks the job as seen when the job's lowest-index node registers. Upstream 25.05 always
picks that node as the batch host, so the two tests agree.

With `0035-node-list-topology-rank` the batch host is the job's lowest ranked node, which is often
a different node. A healthy batch job is then requeued, or failed if it cannot be requeued, the
next time its batch host registers on its own, for example after `slurmd` restarts.

This patch marks the job as seen using the same test as the purge: the registering node is the
job's `batch_host`, looked up by name.

This is not an upstream change. Slurm 26.11 picks the batch host by rank and still marks the job
as seen from its lowest-index node, so keep this patch on 26.11 unless upstream has changed that.

### 0030-per-job-topology-rank.patch

Slurm numbers a step's tasks in node table order, and dynamic nodes are in the table in the order
they registered. `0003-revert-no-dynamic-sort` used to sort the table so tasks came out in node name
order, and was removed because sorting the table under running jobs pairs their per node records
with the wrong nodes.

This patch orders tasks without moving nodes in the table. It is a backport of the per job topology
rank from Slurm 26.05 (ticket 24525). When a job is allocated, the topology plugin gives each of its
nodes a rank from its block (`topology/block`) or leaf switch (`topology/tree`). Step node selection
and the block task distribution follow that rank, so a step's tasks are grouped by block or switch.

It is 26 upstream commits, the 25 of the rank series and the follow-up fix `a88509469a` from Slurm
26.05.6, each applied as upstream wrote it with two exceptions:

- `Add node_ranks to job_resources` (`97512483f7`) leaves out the change to `pack_job_resources()`
  and `unpack_job_resources()`, so the 25.05 job state and wire formats are unchanged.
  `0032-derive-node-ranks` builds the ranks where upstream would have read them back, and this patch
  must not be applied without it.
- `Add topology_[g|p]_get_rank()` (`1488cac01b`) and `Add CR_NO_DIST_TOPO_BLOCK select param`
  (`e1cd351e94`) leave out the parts for `topology/ring` and data_parser v0.0.45, which 25.05 does
  not have. The second also defines `SELECT_NO_DIST_TOPO_BLOCK` as a macro, because 25.05 has
  the `SelectTypeParameters` flags as `CR_*` macros and not as an enum. It is the same bit as
  upstream's.

Known limits, which are the same in Slurm 26.05:

- Only the block task distribution follows the rank, and with ranks it does not pack nodes:
  `srun -m pack` and `SelectTypeParameters=CR_PACK_NODES` have no effect on how many tasks each
  node gets. `0038-step-node-topology-rank` replaces this layout code, so that every distribution
  follows the rank and pack nodes works.
- `SLURM_JOB_NODELIST` and the batch host still follow node table order.

The rank can be turned off with `CR_NO_DIST_TOPO_BLOCK` in `SelectTypeParameters`. Do not set it
until every node runs a build with this patch, because other builds reject the value.

The patch changes `libslurmfull`, the topology and `select/cons_tres` plugins and `slurm.h`, so every
image has to be built with it.

Remove this patch when upgrading to Slurm 26.05, which has the per job rank.

### 0031-topology-rank-name-order.patch

With `0030-per-job-topology-rank` the nodes inside a block or leaf switch keep their node table
order. This patch orders them by name, so tasks are grouped by block or switch and ordered by node
name inside each one.

It is a backport of three commits from Slurm 26.11 (`695f6178b8`, `5d17f22c37`, `983186805d`). The
first is modified: upstream moves the name ordering out of a `topology/flat` option that 25.05 does
not have, so here it adds the shared helper and has `topology/flat` order tasks by name when
`TopologyParam` contains `AlphaStepRank`. Upstream configures that in `topology.yaml`
(`alpha_step_rank: true` on the flat entry), in a form that Slurm 25.05 daemons cannot parse.

Without `AlphaStepRank`, `topology/flat` keeps node table order.

Remove this patch when upgrading to Slurm 26.11. On Slurm 26.05 the two unmodified commits are
still needed, and `topology/flat` uses the upstream `topology.yaml` option.

### 0032-derive-node-ranks.patch

Slurm 26.05 saves each job's node ranks in the job state and sends them to `slurmstepd`. That would
change the 25.05 state and wire formats, so `0030-per-job-topology-rank` leaves it out and this
patch builds the ranks from the topology instead: when `slurmctld` loads job state at a restart or
reconfigure, and when a job is expanded.

This is not an upstream change. What follows from it:

- A job that was already running when `slurmctld` first starts with these patches gets ranks at
  that start, so steps it creates afterwards number their tasks by rank where earlier steps of the
  same job used node table order.
- Ranks are built from the topology at the time of the restart.
- A step created by a `slurmstepd` step manager (`SlurmctldParameters=enable_stepmgr` or
  `--stepmgr`) has no ranks and follows node table order.

It also changes two places that `0030-per-job-topology-rank` leaves as upstream has them:

- At allocation the ranks are only built when the job is being started. Upstream also builds them
  for will-run and test-only passes, which discard the result, and a will-run pass may have no
  partition to take the topology from.
- `job_resources_or()` drops a job's ranks when it replaces the node bitmap. Nothing calls that
  function in 25.05, and upstream removed it in 26.05.

Remove this patch with `0030-per-job-topology-rank`.

### 0035-node-list-topology-rank.patch

With `0030-per-job-topology-rank` a step's tasks are numbered in topology rank order, but the job's
node list and its batch host still follow the node table. A script that takes the first host of
`SLURM_JOB_NODELIST` as its head node, or assumes the batch script runs where task 0 does, can then
pick a different node from the one task 0 runs on.

This patch gives the job's node list and CPU counts to the batch script, `salloc` and `srun` in
rank order (`SLURM_JOB_NODELIST`, `SLURM_NODELIST`, `SLURM_JOB_CPUS_PER_NODE`,
`SLURM_TASKS_PER_NODE`), and picks the lowest ranked node as the batch host. The first listed host,
the batch host and the node of task 0 are then the same node. Output from `scontrol`, `squeue` and
`sacct` is unchanged, and so are the saved state and the RPC formats.

It is a backport of 23 upstream commits, in this order:

- From Slurm 26.11, the part of the topology distribution work that orders what a job is told
  about its nodes: `c10a16caa1`, `a95a4a9492`, `4a622c17df`, `2a05495baf`, `42e6a7f969`,
  `5e55792907`, `8c7c00b795`, `843cb9fb76`, `a26169d97c`, `d20bcba679`, `8dc5f10e0c`, `37e6f23ef2`,
  `13d4c9fb7c`, `c1cae14dd9`.
- From Slurm 26.05, the commits that stop the batch host being worked out again when job state is
  loaded: `bcd6a5d581`, `384bf01ebf`, `b912d789ef`, `c35015c1a1`, `d29b8e9968`.
- From Slurm 26.11, the batch host choice: `1313c89f4a`, `4509468dcd`, `9d38e8e130`, `6baf143dda`.

One is modified: `4a622c17df` moves the code that builds a job's ranks, and here the moved code
keeps the condition from `0032-derive-node-ranks` that only builds them for a job being started.

One change is in `slurmd`: the GRES environment of a prolog run from the batch launch. It is only
reached when `PrologFlags` has no `Alloc`.

It needs `0036-order-map-follows-derived-ranks` and `0028-refresh-batch-job-from-batch-host`.
Remove this patch when upgrading to Slurm 26.11. On Slurm 26.05 the five 26.05 commits are not
needed.

### 0036-order-map-follows-derived-ranks.patch

`0035-node-list-topology-rank` keeps each job's nodes sorted by rank in an order map, which
upstream builds when the job's node bitmap is set. With `0032-derive-node-ranks` the ranks are
built later than that at a `slurmctld` restart or reconfigure, so the map is built without them and
the node lists a running job is given fall back to node table order after a restart.

This patch rebuilds the order map whenever the ranks are derived or dropped, and after
`job_resources_or()` changes the node set.

This is not an upstream change. Remove it with `0032-derive-node-ranks`.

### 0037-tree-leaf-switch-name-order.patch

`topology/tree` ranks a job's nodes by leaf switch, numbering the leaf switches by their position in
`slurmctld`'s switch table. That table is filled in the order the switches are first met while
walking the node table, so with dynamic nodes the same topology can number its leaf switches
differently after a `slurmctld` restart.

With `0032-derive-node-ranks` a running job's ranks are built again at each restart. When the leaf
numbering changes, the job's later steps number their tasks differently from its earlier ones and
its node list changes order, while its batch host stays where it was.

This patch ranks the leaf switches by name, so a job's order depends only on the topology. The
order `scontrol show topology` lists switches in is unchanged.

This is not an upstream change. Upstream saves each job's ranks instead of rebuilding them, so a
running job keeps its order there, but jobs started after a restart can still be ordered
differently from jobs started before it.

### 0038-step-node-topology-rank.patch

With the patches above, a job's node list, batch host and task numbering follow the topology rank,
but each step's own node list still follows the node table. `SLURM_NODEID`,
`SLURM_STEP_NODELIST`, `SLURM_STEP_TASKS_PER_NODE` and, inside a step, `SLURM_TASKS_PER_NODE` then
disagree with the job's node list: the node with `SLURM_NODEID=0` is not always the first host of
`SLURM_JOB_NODELIST` or the node running task 0. Launchers that take a node rank from
`SLURM_NODEID`, such as `torchrun --node_rank`, hang.

This patch has `slurmctld` build each step's node list in rank order before the tasks are laid
out, so the step's variables agree with the job's. The task layout code goes back to what Slurm
25.05 ships, because it no longer needs to sort: block, cyclic and plane distributions and pack
nodes all follow the order of the list they are given.

It is a backport from Slurm 26.11, in this order: `5afec90d1c`, `8ae05038c5`, `b27aadc980`,
`bcc4115569`, `e1385e0660`, `d82e28200d`, `11d2ab922b`, `af074f66b8`, `8dcc29b5ae`, part of
`c7eeeafbe1`, `34cba7b92e`, `141fd3c79e`, `4f991b67ff`, `410368ef78` and `509ef41450`, with a unit
test of ours for the layout. What differs from upstream:

- Hunks for `_cap_step_mem()` and other code that 25.05 does not have are left out.
- From `c7eeeafbe1` only the helper that walks a step's nodes in the step's own order is taken. It
  is needed so that a step with an arbitrary distribution, and any step being torn down, pairs its
  per-node counts with the right nodes. The change to how an arbitrary distribution orders its
  nodes is not taken.
- `509ef41450` is required with dynamic nodes: without it, tearing down a step whose node has been
  deleted reads a bad index in `slurmctld`.

No RPC or state format changes. What changes is the order of the step's node list and of the
per-node arrays saved and sent with it, and every reader finds its position by name in that list:

- `slurmd`, `slurmstepd` and `srun` need no change, so the variables follow the rank as soon as
  `slurmctld` runs this patch.
- A step created before the patch keeps its own order until it ends.
- After a rollback to an image without this patch, a running step with different task counts per
  node has its CPUs and memory returned to the wrong nodes of its job.
- A step's node list in `sacct` is no longer sorted. `scontrol show step` and `squeue -s` sort it
  themselves and look the same as before.
- A step that would include a node with no free CPUs fails to start with an error. Before, that
  node was skipped silently.
- Steps created by a `slurmstepd` step manager are unchanged and follow node table order.

Remove this patch when upgrading to Slurm 26.11.

### 0039-job-node-list-bitmap-order.patch

Slurm keeps a job's per-node data, such as the job's GRES in the prolog and epilog and the node
positions in its credential, in the order of the job's node list as it was built at allocation,
which is node table order. When a job loses a node (`scontrol update` to shrink it, or a node
failure with `--no-kill`) or is expanded, `slurmctld` rebuilt that list sorted by name. With
dynamic nodes the node table is not in name order, so after such a change the per-node data could
refer to the wrong node.

This patch rebuilds the list in node table order in those places. It is upstream commit
`e39b2f3a43` from Slurm 26.11, without its change to `stepmgr_kill_steps_on_resize()`, which 25.05
does not have.

Remove this patch when upgrading to Slurm 26.11.
