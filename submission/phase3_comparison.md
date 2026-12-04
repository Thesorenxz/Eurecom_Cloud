# Phase 3 — Comparison Writeup

## 1. Facts from your runs

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->33.2<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.006<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->2.9<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->3<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->3<!--/answer--> |

**Explain the timings.**

<!--answer:timing_explanation-->
Ranking: local single process (0.006 s) < Spark (2.9 s) < cloud MapReduce (33.2 s). The like-for-like comparison is local versus cloud: the same word count over the same 60 documents. The cloud job is about 5,500 times slower, and none of that is computation, since counting words in 60 short documents takes milliseconds. The time goes to coordination: Cloud Workflows steps, one HTTP invocation per task, function instances starting from zero, and Cloud Storage reads and writes for every shuffle file, plus the retries of the chaos run. Spark ran a heavier job (two reduceByKey and a join) on one machine in 2.9 s, about ten times faster than the cloud job, which shows the cloud job's time is mostly overhead, not work.
<!--/answer-->

**What the counts tell you.**

<!--answer:counts_interpretation-->
The Spark job has 3 stages, separated by shuffle boundaries caused by wide operations: the reduceByKey in term_freq, the reduceByKey in doc_freq and the join; narrow operations (flatMap, map) stay inside a stage. In the chaos run I counted 3 retried attempts out of 19 attempts in total (16 tasks plus their retries), about 16%. That is lower than the roughly 30% that --chaos 0.3 should produce on average, but with so few attempts the observed rate varies a lot from run to run, so it is plausible.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

<!--answer:transformations_vs_actions-->
flatMap, map, reduceByKey and join are transformations: they are lazy and only describe a new RDD. collect is the only action. Running build_tfidf_rdd executed nothing: it just built the lineage, which toDebugString prints, and no task ran. Running collect triggered the whole pipeline at once: Spark cut the lineage into stages at the shuffles, ran the tasks and returned the rows to the driver.
<!--/answer-->

<!--answer:lineage_recovery-->
If the worker holding one output partition of the first reduceByKey (term_freq) died, Spark would recompute only that partition from its lineage, not the whole job. It would reuse every other partition, and it would restart at the shuffle boundary of that reduceByKey, re-reading the map-side shuffle output of the earlier stage (the flatMap over the documents), recomputing that earlier stage only if its shuffle files were lost too.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows: the mr-wordcount workflow defined in workflow.yaml, which fans out the tasks, waits for them and retries failures.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The mr-worker Cloud Run function (main.py, entry point mr_worker), whose instances run map_wc, shuffle and reduce_wc.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->The Cloud Storage bucket eurecomgpt-512916-eurecomgpt, which holds the input splits, the shuffle files and the output partitions under the mr-* job folder.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->The partition() function in mapreduce.py, which computes zlib.crc32(word) modulo the number of reducers (4).<!--/answer-->

**The barrier.**

<!--answer:barrier_location-->
The barrier is the parallel for-loop of the map phase: the workflow does not move to the next sequential step, reduce_phase, until every branch of that loop has finished, so no reducer starts before the last mapper is done.
<!--/answer-->

**Idempotence.**

<!--answer:idempotence-->
The worker writes each task's output to a file whose name depends only on the task (job, split, partition) and overwrites it, so running the same task twice leaves exactly the same result. A retry after a crash, or a duplicate attempt, is therefore harmless. If run_map appended its pairs instead, a retried task would add its pairs a second time, the shuffle file would hold duplicates and the word counts would be inflated, so the answer would no longer match the local reference.
<!--/answer-->

**The chaos run.**

<!--answer:chaos_observations-->
With --chaos 0.3, Logs Explorer showed 3 requests to mr-worker answered with 503 (the simulated crashes) out of 19 attempts. The workflow retried those tasks and the execution still ended in SUCCEEDED; the final answer was identical to the local reference (matches_local is true, 2221 distinct words), at the cost of a few extra seconds (33.2 s).
<!--/answer-->
