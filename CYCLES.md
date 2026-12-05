# CYCLES - Sheduler

**Only one worker runs / jobs tall ** - only looked at front of queue, large cpu job at front blocked all smaller Io jobs behid it 

**Budget goes over 100 ** - 'on_dispatch' reserved a worker slot but *not* the jobs 'cpu_cost'; budget was only counted in 'on_start', so many jobs could be dispatched before any of them started

**jobs stop after a quite pause ** - 'should_stop' returned 'true' when 'completed == arrived' even if arrivals are still open, so a single early job could shut the manager down before the next arrival. 

---



## Step 1) Comprehension || Understand the problem

What is needed? Fix and improve the time it takes to complete jobs. 
I can only change solution.rs and test.rs 
Need to add test while leaving baseline client test intact
Need to submit fork with Cycles.md at the top level
Involves 5 steps
A job manager with 8 workers, 100 budget points, and 1000 jobs
Only 1 worker is running
Budget is over 100
Jobs stop running if there is a quite pause

## Step 2) Engagement

Maybe use Vec or VecDeque in pop, search for any job that fits, not just the front
Maintain separate queues for lo and Cpu, dispatch for the appropriate queue based on free capacity 
Reserve budget to comply with the spec and prevent budget overrun 
Scan the queue for any job that fits. 
It runs, there is no bugs! need to read step by step to understand the code
compare to 'client.md' 
noticed that highest job is the first it there a way to make this more efficient? 


## Step 3) Discourse

**Jaime Carrizales** - For our first attempt I ran the original tests just to see what was wrong with the program. We got 10 passed, 7 failed and 1 ignored. Looking at the output we saw that multiple jobs were being dispatched while the budget was still showing zero and the program was stopping before all the jobs arrived. Like we previously mentioned we need to count the budget when the job is dispatched and release it when the job is done instead of counting it when it starts running. Our first idea was to move the budget calculation to dispatch and see if that fixes some of the issues. After making this change we ran the tests again and got 14 passed, 3 failed and 1 ignored. This fixed four of the issues we had so now we wanted to tackle the manager stopping early. We saw that the program was stopping after completing the first job even though there were more jobs that were supposed to arrive. The `should_stop()` function checks if the jobs that arrived are completed but that doesn't mean all the jobs have arrived yet. We changed the function so that the manager only stops when the producer is done, the queue is empty and all the work is completed. After this we got 17 passed, 0 failed and 1 ignored. Now this is where I got stuck a little bit because even though all the tests were passing we still had the problem mentioned in the README about only one worker running at a time. We noticed that the problem was because the lock stays held while the job is running. We thought about separating the part where the worker receives the job from the part where it actually runs the job so that the other workers can grab jobs too. After doing this we ran the tests again and got 17 passed, 0 failed and 1 ignored. The tests finished in 0.52 seconds which was faster than before. Now that we had fixed the reported bugs we wanted to improve how the jobs are picked from the queue. The problem was that if the first job didn't fit the available budget then all the other jobs would have to wait even if some of those jobs could fit. We read that the client allows us to pick jobs in any order as long as they fit the available capacity. So we thought about going through the queue and picking the first job that fits instead of only checking the front. We changed the `pop()` function to do this and ran the tests again and all 17 passed. Now we wanted to make our own tests to make sure that the workers can actually run at the same time and that the new `pop()` function can skip over jobs that don't currently fit. We looked at some of the tests that were already provided and used similar functions to make our own tests. I also decided to ask AI to help provide some tests because I honestly didn't really know how to test these two things and wanted to see how they could be implemented. We added two tests at the bottom of `tests.rs` without changing any of the existing tests. After running everything we got 19 passed, 0 failed and 1 ignored. Both of our new tests passed. We then wanted to compare the speed of our solution with Baseline. We ran the performance comparison twice and both tests passed with all 1000 jobs completed but our solution was 0.99% slower the first time and 2.74% slower the second time. So we decided to try prioritizing jobs with longer durations so that they could start earlier instead of leaving them until the end. We changed the `pop()` function again and all 19 tests passed but the performance comparison showed that our solution was now 3.04% slower than Baseline. Since prioritizing longer jobs didn't improve the speed we tried prioritizing jobs based on their cost instead. The jobs that cost 35 take up more of the budget so I wanted to try running those earlier while still allowing smaller jobs to run when they fit. We changed the `pop()` function again and the comparison test passed but our solution was still 4.71% slower than Baseline. Even though our program was working we were still not fast enough. We decided to do a little bit of research and came across something called backfilling which uses estimated completion times to decide when other jobs can run. The main idea is to keep track of when each running job is expected to finish by adding its duration to the current time when it gets dispatched. This helps us estimate when enough budget will become available for the first job and decide if another job can run in the meantime. The way we implemented backfilling was by adding a vector to keep track of the estimated finish times and costs of the running jobs. If the first job fits then it gets picked, but if it doesn't fit the program looks for another job that can finish before the first job is expected to run or can run using the extra budget without delaying it. These are still estimates since jobs might not finish exactly when expected. We also added a third test with the help of AI to check that a shorter job can be picked while a longer job that could delay the first job is not picked. Backfilling was a little hard for me to understand and implement so we got some help from Google as well as ChatGPT for more explanation on how it works. It also reminded me of some of the scheduling algorithms we learned in my Operating Systems class. At first we were doing something similar to FIFO and now we were looking at the duration of jobs which reminded me of Shortest Job First and Shortest Remaining Time. They aren't exactly the same as backfilling but I noticed some similarities between them. After implementing backfilling we ran the performance comparison again and finally got a positive result. Baseline finished in 41.855 seconds and our solution finished in 38.581 seconds. We saved 3.274 seconds which is a 7.82% improvement and all 1000 jobs were completed successfully.


## Step 4) Reflections 

concurrency is really difficult. the test passed but i was still confused as to what to fix. The bugs were invisible until I traced back to specific line. i noticed a FIFO queue wasted the pool the moment a big job arrives is a two-line fix. the policy owns the dispatch decision, not the queue order. I had to reserve resources at dispatch not at the start and any resource counter must be moved at the exact moment the scheduler commits the resource. Additionaly, a sonsumer cant know the work is done just because the queue is empty and needs to signal the producer has closed. Additionally i had an issue where the test added was not fast enough so I had to make a few changes to the test. 