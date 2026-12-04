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
