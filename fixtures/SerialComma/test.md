The record contains the key, the value, and the expiry.

The record contains the key, the value and the expiry.

The worker retries once, or the queue requeues the task.

A worker can retry, skip, or fail the job.

If the run fails, the agent keeps the log, the branch, and the patch.

If the lease expires first, the reaper re-queues the job, and an open re-queues
the claims.

When a writer stops, the reader detects it, and the inbox keeps its entries.

A producer enqueues a batch, and each job enters as pending, or as scheduled
until its time.
