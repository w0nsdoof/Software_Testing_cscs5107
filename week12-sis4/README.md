# SIS 4: Simple performance test

CSCS5107 Software Testing and Debugging, KBTU, Fall 2026. Student: Zhumabayev Askar.

A load test of the week 12 practice server (`target.py`) with Locust, at five load levels, run against my own machine on `127.0.0.1` only. The prediction below was written and committed before the first run.

## Run it

Two terminals, both in `week12-sis4/`.

Terminal 1, the target:

```bash
python3 target.py
# listening on http://127.0.0.1:8000
# capacity: 10 / 0.05 s = 200 requests per second
```

Terminal 2, Locust. I used `uv` so the Locust version is pinned without touching the system Python:

```bash
uv run --no-project --with locust==2.48.0 locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 100 -r 50 -t 70s --reset-stats --csv results/u100 --only-summary
uv run --no-project --with locust==2.48.0 locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 150 -r 50 -t 70s --reset-stats --csv results/u150 --only-summary
uv run --no-project --with locust==2.48.0 locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 200 -r 50 -t 70s --reset-stats --csv results/u200 --only-summary
uv run --no-project --with locust==2.48.0 locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 250 -r 50 -t 70s --reset-stats --csv results/u250 --only-summary
uv run --no-project --with locust==2.48.0 locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 300 -r 50 -t 70s --reset-stats --csv results/u300 --only-summary
```

Without `uv` it is the same with plain pip:

```bash
pip install locust==2.48.0
locust -f locustfile.py --host http://127.0.0.1:8000 --headless -u 100 -r 50 -t 70s --reset-stats --csv results/u100 --only-summary
```

One level at a time, with a 10 s pause between levels, and the same target process for all of them. Each run writes `results/uN_stats.csv`, `uN_stats_history.csv`, `uN_failures.csv` and `uN_exceptions.csv`.

## Conditions

| What | Value |
|------|-------|
| Machine | My desktop PC: AMD Ryzen 5 7500F, 6 cores, 12 threads |
| OS | Windows host, Ubuntu 26.04.1 LTS under WSL2, kernel `6.18.33.2-microsoft-standard-WSL2`. I could not read the Windows version from inside WSL |
| Visible to WSL2 | 12 CPUs, 15 GB RAM (`lscpu`, `free -g`) |
| Target | `target.py` on system `python3` 3.14.4 |
| Load generator | Locust 2.48.0 on Python 3.13.15 (through `uv`), one process, same machine as the target |
| Network | Loopback only, `127.0.0.1:8000` |
| Load profile | 100, 150, 200, 250, 300 users, spawn rate 50 users/s, 70 s per level |
| Duration | `--reset-stats` clears the stats when spawning ends (2 to 6 s), so every level has at least 64 s of steady-state data |
| Data | None. Both endpoints are stateless and return a fixed JSON body of about 30 bytes |

## What I changed in the target

One line: `WORKERS = 10` instead of 5. Everything else, including `WORK_SECONDS = 0.05`, is the class version.

The class server saturates at 100 req/s, which the class already measured. Doubling the workers moves the theoretical capacity to 10 / 0.05 = 200 req/s, so the test checks whether the knee moves the way Little's Law says it should, and not just whether I can repeat the class result.

## Workload model

`locustfile.py` is the class file, unchanged:

- `GET /items` and `GET /items/[id]` in a 7:3 ratio (`@task(7)`, `@task(3)`);
- think time `between(0.5, 1.5)`, so 1.0 s on average.

Where the mix came from: I assumed it. There is no real system behind this and no analytics, so I kept the class ratio (people browse lists more often than they open one item). For this target the ratio does not change anything, because both endpoints do the same work.

## Requirement

With **100 concurrent users** on the **7:3 mix of `GET /items` and `GET /items/[id]`**: p95 under **100 ms**, p99 under **150 ms**, error rate under **1%**, sustained for **60 s**, on **my PC** (target and Locust both on localhost, WSL2, 12 CPUs, 15 GB RAM) with **no data** (the endpoints are stateless and return a fixed JSON body).

## Prediction (written before the first run)

Closed model: every user sends one request, waits for the answer, thinks for 1.0 s on average, then sends the next one.

- Service time S = 0.05 s, 10 workers, so capacity = 10 / 0.05 = **200 req/s**.
- Below the knee one user sends 1 / (1.0 + 0.05) = **0.95 req/s**.
- The knee is where the users ask for more than 200 req/s: 200 / 0.95 = about **210 users**.
- Offered load = users x 0.95, what the users would send if nothing queued. Throughput is what the server actually completes.
- Above the knee throughput stays at 200 and the extra users wait in the queue. From N = X (Z + R) the mean response time is R = N / 200 - 1.0. The queue is roughly first in, first out, so p50 should be close to that mean, with p95 and p99 above it.

| Users | Offered req/s | Predicted throughput (req/s) | Predicted response time |
|-------|---------------|------------------------------|-------------------------|
| 100 | 95 | 95 | about 50 ms |
| 150 | 143 | 143 | about 50 ms |
| 200 | 190 | 190, maybe a bit less (95% busy, some queueing) | 50 ms median, p95 starts to grow |
| 250 | 238 | 200 | mean about 250 ms (250 / 200 - 1) |
| 300 | 286 | 200 | mean about 500 ms (300 / 200 - 1) |

I also expect:

- the measured plateau a little under 200 req/s, because a request holds its worker for slightly more than the 50 ms sleep;
- 0% errors at every level. Locust in this setup has no client timeout, so above the knee requests wait in the queue instead of failing. 0% errors above the knee does not mean the system is healthy;
- the requirement to pass at 100 users, since 100 users is only about half of capacity.

## Results

From the `Aggregated` row of each `results/uN_stats.csv`. Percentiles are exactly as Locust wrote them (it rounds them), throughput is rounded to 0.1 req/s. Offered load is users x 0.95 from the prediction, throughput is what the server completed.

| Users | Offered req/s | Throughput (req/s) | p50 (ms) | p95 (ms) | p99 (ms) | Error rate |
|-------|---------------|--------------------|----------|----------|----------|------------|
| 100 | 95 | 95.1 | 51 | 51 | 120 | 0% (0 of 6554) |
| 150 | 143 | 142.7 | 51 | 66 | 110 | 0% (0 of 9693) |
| 200 | 190 | 187.2 | 63 | 110 | 140 | 0% (0 of 12527) |
| 250 | 238 | 198.9 | 260 | 310 | 350 | 0% (0 of 13108) |
| 300 | 286 | 198.9 | 510 | 560 | 600 | 0% (0 of 12914) |

Locust did not print a CPU usage warning in any of the five runs.

**Requirement at 100 users: pass.** p95 51 ms (under 100), p99 120 ms (under 150), 0% errors, over 68 s.

The same thresholds still hold at 150 users (p95 66, p99 110). At 200 users they fail: p95 is 110 ms.

## Prediction vs measured

| Users | Predicted | Measured | Verdict |
|-------|-----------|----------|---------|
| 100 | 95 req/s, about 50 ms | 95.1 req/s, p50 51 ms | right |
| 150 | 143 req/s, about 50 ms | 142.7 req/s, p50 51 ms | right |
| 200 | 190 req/s or a bit less, median 50 ms, p95 starts to grow | 187.2 req/s, p50 63 ms, p95 110 ms | throughput right, latency worse than I said |
| 250 | 200 req/s, mean about 250 ms | 198.9 req/s, p50 260 ms | close |
| 300 | 200 req/s, mean about 500 ms | 198.9 req/s, p50 510 ms | close |

The errors were 0% everywhere, as predicted. That is not a sign of health: at 300 users every request waited about half a second, and nothing in the setup turns waiting into a failure.

### Where the gap comes from

Capacity is 198.9, not 200. If 10 workers complete 198.9 req/s, one request holds a worker for 10 / 198.9 = 50.3 ms, not 50 ms. Two things in `target.py` can add that 0.3 ms:

- `time.sleep(0.05)` never sleeps exactly 50 ms, it can only overshoot;
- the `with gate:` block also wraps `json.dumps`, `send_response`, the headers and `wfile.write`, so the gated time is the sleep plus building and sending the response.

I could not split the 0.3 ms between the two without timing inside the handler, which I did not do. The client side adds a bit more on top: the fastest request Locust saw was 50.5 ms and the median at 100 users was 51 ms, so loopback plus Locust's own request handling is under 1 ms. Locust and the target shared the machine, but with 12 CPUs and no CPU warning from Locust I do not think the load generator held the numbers down. I did not measure the target's own CPU use.

At 200 users there was more queueing than I expected. At 187.2 req/s the workers are 94% busy, and at that utilisation requests already wait for a free worker some of the time. The closed model still explains the throughput if I plug in the measured mean response time of 71.6 ms instead of 50: 200 / (1.0 + 0.0716) = 186.6 req/s, against 187.2 measured. My mistake was assuming the median stays at 50 ms right up to the knee.

Above the knee the formula works once I use the measured plateau. Mean R = N / X - Z:

| Users | R from N / 198.9 - 1.0 | Measured p50 | Measured mean |
|-------|------------------------|--------------|---------------|
| 250 | 257 ms | 260 ms | 259.6 ms |
| 300 | 508 ms | 510 ms | 506.3 ms |

The extra users just sit in the queue, so p50 lands on the mean, and p95 and p99 are only 50 to 90 ms above it.

The 1.3 s outliers. Every level has a maximum of 1.4 to 3.2 s and a 99.9th percentile of 1300 ms or more. In `results/u100_stats_history.csv` the maximum of 1399 ms is already there 3 s after the stats reset, and the cumulative p99 then falls from 1300 ms (9 s) to 260 ms (27 s) and 120 ms (end). So the slow requests come right after spawning, when every new user opens its first connection at once. My guess is the listen queue: `ThreadingHTTPServer` keeps the default `request_queue_size = 5`, so in a burst of new connections some SYNs are dropped and the client retries after about 1 s. I did not capture packets to prove it. It matters for the requirement, because the p99 of 120 ms at 100 users is mostly this start-up tail, not steady state.

The target's stderr also printed 72 `BrokenPipeError` and 12 `ConnectionResetError` across the five runs. I believe these are requests still in flight when Locust stopped and closed its connections, since Locust recorded no failures, but I did not check which run each came from.

## Where the knee is

Throughput rises with users up to 200 (95.1, 142.7, 187.2) and stops at 250 and 300 (198.9 both). So the knee is between 200 and 250 users. The point estimate is plateau x (Z + S) = 198.9 x 1.05 = about 209 users, which matches the predicted 210.

For the requirement the useful limit is lower: p95 already crosses 100 ms at 200 users, so with these thresholds the system is good for somewhere between 150 and 200 users.

## Conclusion

Doubling `WORKERS` from 5 to 10 doubled the capacity to 198.9 req/s and moved the knee to about 209 users, as Little's Law said. The requirement holds at 100 and 150 users and fails at 200.

On a real system I would first find what plays the part of `WORKERS`: the size of the web server's worker or thread pool and of the database connection pool, and check which one fills first under this load (pool wait time, active connections). Raising it only helps if the requests are waiting, like the `sleep` here. If they are using CPU, more workers just share the same cores and the knee does not move. I would also raise the listen backlog and rerun with a longer ramp, so the p99 reflects steady state rather than connection setup.

## AI appendix

TODO
