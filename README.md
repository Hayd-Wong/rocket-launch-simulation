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
in the ready queue makes an attempt. 20% of attempts slip 1–3 days for weather, and the rocket stays
first in line; the rest succeed 90% of the time (the rocket goes to refurbishment) or fail (the rocket
is retired).

Each run reports the successful and failed launches, the average ready-queue length, how busy
refurbishment was (rockets in refurbishment ÷ fleet size), and a chi-square test of the gaps between
successful launches against a Poisson distribution. The saved run had 9 successful launches and
3 failures, an average of 2.76 rockets waiting, refurbishment use of 0.09, and χ² = 314.3
(p < 0.001), so its launch gaps did not fit a Poisson distribution. That verdict changes from run to
run: over 400 runs, the gaps passed the Poisson check in about a third of them. Most runs (80%) have
9–13 successful launches and 0–3 failures.

## Changes since the class version

- Fixed: when a launch slipped for weather, the rocket left the ready queue for good. It now goes
  back to the front of the line. In the class version an average run lost about 2.8 of the 5 rockets
  this way, and in about half of runs no rocket was left by day 100. Both cells were re-run with the
  fix, so the saved outputs and the plot above are new.
- The notebook as submitted is in the
  [first commit](https://github.com/Hayd-Wong/rocket-launch-simulation/blob/19aba95/rocket_launch_simulation.ipynb).

## Limits

- Failed rockets aren't replaced: `PRODUCTION_TIME` (15 days) is set but not used yet.
