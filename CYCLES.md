Changes made

1. Removed FIFO head-of-line blocking.
   The original policy would only dispatch the front task.
   If the front task did not fit available capacity, all
   remaining tasks were blocked even when some could run.

   The policy now selects the first waiting task that fits
   current capacity.

2. Fixed scheduler shutdown behavior.
   The original scheduler could stop when the queue became
   temporarily empty and all currently arrived jobs had
   completed, even if additional jobs would arrive later.

   Shutdown now requires:
     - producer finished
     - queue empty
     - all arrived work completed

Tests added

- fit_aware_dispatch_skips_blocking_head_job
- scheduler_does_not_stop_when_producer_still_alive
- scheduler_stops_after_producer_done_and_queue_empty

Effect

The solution improves throughput and reduces makespan by
eliminating head-of-line blocking while preserving worker
and CPU capacity constraints.