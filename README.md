# Reusable Rocket Launch Simulation

A Python simulation of a small fleet of reusable rockets, from my IE 4510 (Simulation Modeling)
class project, Fall 2024. Five rockets take turns launching over 100 days. Bad weather grounds
launches, some launches fail, and rockets that fly go through a refurbishment queue before they can
fly again. The notebook prints a day-by-day log, plots the queues, and tests whether the gaps between
successful launches fit a Poisson distribution.

![Ready-queue length over the 100 days of one run](images/queue-length.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook rocket_launch_simulation.ipynb
```

The notebook has two cells: the first version of the model, then a second version that adds
Markov-chain weather, the plots and the launch-interval test. Each one runs on its own. There's no
random seed, so every run gives different numbers; the saved outputs are from one run.

## The model

One step is one day, from day 0 to day 100.

| Setting | Value | Meaning |
| --- | --- | --- |
| `NUM_ROCKETS` | 5 | rockets in the fleet, all ready on day 0 |
| `LAUNCH_INTERVAL` | 7 days | wait after a launch before the next attempt |
| `FAILURE_PROB` | 0.1 | chance a launch fails; the rocket is retired |
| `REFURBISHMENT_TIME` | 5 days | turnaround after a successful flight |
| `WEATHER_DELAY_PROB` | 0.2 | chance an attempt slips 1–3 days for weather |
| `MAX_SIMULATION_TIME` | 100 days | length of the run |

Each day, rockets that have finished refurbishment rejoin the ready queue. In version 2 the weather
is also a two-state Markov chain: a Good day stays Good 80% of the time, a Bad day clears 40% of the
time, and nothing launches on a Bad day. Otherwise, when the next launch day comes, the first rocket
in the ready queue makes an attempt. 20% of attempts slip 1–3 days for weather; the rest succeed 90%
of the time (the rocket goes to refurbishment) or fail (the rocket is retired).

Each run reports the successful and failed launches, the average ready-queue length, how busy
refurbishment was (rockets in refurbishment ÷ fleet size), and a chi-square test of the gaps between
successful launches against a Poisson distribution. The saved run had 11 successful launches and
2 failures, an average of 2.36 rockets waiting, refurbishment use of 0.11, and χ² = 10.94
(p = 0.36), so its launch gaps were consistent with a Poisson distribution.

## Limits

- A weather slip takes the rocket out of the ready queue without putting it back, so delayed
  rockets drop out of the run. That's why the ready queue in the saved run empties near the end.
- Failed rockets aren't replaced: `PRODUCTION_TIME` (15 days) is set but not used yet.
