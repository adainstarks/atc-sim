# Air Traffic Control Simulator: Sorted Vector vs. Heap

CSCI 3110 (Algorithms and Data Structures) semester team project, MTSU, Fall 2026.
Team: William Starks, Kyle Penton, Pau Mang, Heidtmann Oppong.

An airport tower keeps a list of incoming flights and must always land the one due soonest. Flights join the list, run late or early, and get cancelled or diverted. We store that list three ways, a **sorted vector**, a **binary heap with lazy deletion** and an **indexed heap**, and measure which keeps up best as traffic grows. The data is 109,781 real flights into Atlanta (ATL) from May to August 2026.

## Status: complete

All three structures pass `make test` and `./atc check`, landing all 107,500 landed flights in the order they really landed. The final benchmark, table and charts are in `results/`.

| Part | Built by |
|---|---|
| Real data, loader, simulator, benchmark and unit tests | William |
| Structure A: sorted vector | William |
| Structure B: binary heap with lazy deletion | Kyle |
| Structure C: indexed heap, our independent research | Pau |
| Results script, final benchmark, table and charts | Heidtmann |

William came up with the project, led the team, and reviewed and merged everyone's pull requests.

## Results

Average time in milliseconds over 5 runs per size, built with g++ -O2. Lower is better.

| Flights | Structure | Add | Delay | Remove | Land | Total |
|---:|---|---:|---:|---:|---:|---:|
| 1,000 | A: sorted vector | 0.080 | 0.156 | 0.006 | 0.002 | **0.245** |
| 1,000 | B: heap, lazy deletion | 0.027 | 0.020 | <0.001 | 0.127 | **0.174** |
| 1,000 | C: indexed heap | 0.071 | 0.018 | 0.003 | 0.095 | **0.187** |
| 10,000 | A: sorted vector | 2.64 | 7.38 | 0.048 | 0.023 | **10.1** |
| 10,000 | B: heap, lazy deletion | 0.280 | 0.190 | 0.001 | 1.57 | **2.04** |
| 10,000 | C: indexed heap | 0.657 | 0.105 | 0.014 | 1.46 | **2.23** |
| 100,000 | A: sorted vector | 415 | 1,462 | 20.4 | 0.345 | **1,898** |
| 100,000 | B: heap, lazy deletion | 2.68 | 1.89 | 0.008 | 16.5 | **21.0** |
| 100,000 | C: indexed heap | 9.43 | 1.66 | 0.241 | 26.0 | **37.3** |

Total time relative to the sorted vector (above 1 means faster than the vector):

| Flights | B: heap, lazy deletion | C: indexed heap |
|---:|---:|---:|
| 1,000 | 1.40x | 1.31x |
| 10,000 | 4.95x | 4.51x |
| 100,000 | 90.23x | 50.88x |

![Total run time vs. number of flights](results/total-time.png)

![Time spent in each phase](results/phase-times.png)

### What we found

- **The heaps win as traffic grows.** At 100,000 flights the lazy-deletion heap finished in 21.0 ms and the indexed heap in 37.3 ms, against 1,898 ms for the sorted vector: 90x and 51x faster.
- **The vector scales the way we predicted.** From 10,000 to 100,000 flights its add time grew 157x and its delay time 198x, which fits O(n) per operation and O(n²) for a whole run. Both heaps grew 10–17x for each 10x more flights.
- **The vector still lands fastest.** Landing is a `pop_back`, so its land phase took 0.345 ms at 100,000 flights, against 16.5 ms and 26.0 ms for the two heaps.
- **Lazy deletion beat the indexed heap at every size.** The indexed heap was slightly faster at delays (1.66 vs. 1.89 ms at 100,000 flights), but slower at adds, removes and landings. Our read: keeping its position table in sync on every swap cost more than the stale copies lazy deletion leaves behind on this data.
- **At 1,000 flights it barely matters.** All three finish within 1.4x of each other.

The raw runs are in `results/results.csv`. The first measurement, from November 4, covered the sorted vector only and is kept in `results/first-run-2026-11-04-sorted-vector.csv`.

## Getting started

You need g++ with C++17, make and git. On Windows, use WSL, or MinGW with the commands under "Without make".

```sh
git clone https://github.com/adainstarks/atc-sim.git
cd atc-sim
make            # builds ./atc and ./test_queues
make test       # unit tests for all three structures
./atc demo      # lands the first 1,000 flights and prints the first landings
./atc check     # each structure must land every flight in the real order
./atc bench     # times each structure at 1,000, 10,000 and 100,000 flights
```

Run `./atc` from the repo folder, since it reads `data/atl_arrivals.csv`.

To rebuild the table and charts from a new benchmark (needs Python 3 and matplotlib):

```sh
./atc bench
python3 scripts/plot_results.py
```

Without make:

```sh
g++ -std=c++17 -O2 -Isrc src/*.cpp -o atc
g++ -std=c++17 -O2 -Isrc tests/test_queues.cpp src/Flight.cpp src/Simulation.cpp src/SortedVectorQueue.cpp src/LazyHeapQueue.cpp src/IndexedHeapQueue.cpp -o test_queues
```

GitHub Actions builds the code, runs the unit tests and checks the landing order on every push.

## How the simulation works

Each flight's id is its row number in `data/atl_arrivals.csv`. Its key is its arrival time in minutes since May 1, 2026, 00:00 Atlanta time. Flights due the same minute land in id order, so every structure must produce exactly the same landing order.

One run on the first N flights has four phases, each timed separately:

1. **Add.** All N flight plans join the list in a shuffled order. The seed is fixed, so every structure and every run gets the same order.
2. **Delay.** Every flight that landed early or late moves to its real arrival time. That's 98.6% of the flights that landed.
3. **Remove.** Cancelled and diverted flights leave without landing.
4. **Land.** The earliest flight lands, over and over, until the list is empty.

After the run, outside the timing, the landing order is compared with the order the planes really landed in. A structure that gets it wrong is flagged.

Only the calls to the structure are timed. Loading the CSV and working out the schedule happen before the clock starts. `bench` repeats each size 5 times and writes every run to `results/results.csv`.

## The interface

Every structure is a class derived from `ArrivalQueue` in `src/ArrivalQueue.h`:

| Function | What it does |
|---|---|
| `addFlight(id, arrival)` | A flight joins the list |
| `delayFlight(id, newArrival)` | Its arrival time changes, later or earlier |
| `removeFlight(id)` | Cancelled or diverted: it leaves without landing |
| `landNext(id, arrival)` | Removes the earliest flight and reports it. Returns false if the list is empty |
| `size()` | How many flights are still waiting |

Ids run from 0 to `maxFlights - 1`, the number passed to the constructor. Each id is added once. `delayFlight` and `removeFlight` are only called for flights still in the list.

## Big-O predictions

n is the number of flights in the list. These were our predictions before the heaps were written; the results above bear them out.

| Operation | A: sorted vector | B: heap with lazy deletion | C: indexed heap |
|---|---|---|---|
| Land next | O(1): `pop_back` | O(log n) amortized, including popping stale copies | O(log n) |
| Add | O(n): binary search, then `insert` shifts entries | O(log n) | O(log n) |
| Delay | O(n): erase and insert again | O(log n): push a new copy; the old one goes stale | O(log n): sift up or down in place |
| Remove | O(n): `erase` shifts entries | O(1): mark it gone | O(log n) |
| A whole run of n flights | O(n²) | O(n log n) | O(n log n) |

## The data

The data is the Bureau of Transportation Statistics' Airline On-Time Performance data, May–August 2026. It has every domestic flight by the major U.S. airlines that was scheduled to land at ATL, sorted by scheduled arrival:
- 109,781 flights in all
- 107,500 landed: 66% early, 33% late
- 1,781 cancelled and 500 diverted

The benchmark sizes are the first 1,000 rows (about May 1–2), the first 10,000 (through May 12) and the first 100,000 (through August 20). `data/README.md` has the citation, the columns and how the file was made.

## AI use

The course handout allowed AI on this project, for code, debugging, data preparation, testing and graphing, as long as we disclosed it. Every file with meaningful AI help has an A.I. Disclaimer at the top, and `docs/ai-use-log.md` records who used which tool for what and how we checked it. Every structure had to pass `make test` and `./atc check`, each of us had to be able to explain our own part, and every number in this README comes from a benchmark we actually ran.

## Repo layout

```
src/ArrivalQueue.h            the interface, Entry (arrival, id) and NotWrittenYet
src/Flight.h, Flight.cpp      one flight, and the CSV loader
src/Simulation.h, .cpp        builds the schedule from the data; runs and times the 4 phases
src/SortedVectorQueue.h, .cpp Structure A (William)
src/LazyHeapQueue.h, .cpp     Structure B (Kyle)
src/IndexedHeapQueue.h, .cpp  Structure C, research (Pau)
src/main.cpp                  ./atc demo | check | bench
tests/test_queues.cpp         unit tests, run on every structure
scripts/prepare_data.py       rebuilds the data from BTS (not needed: the CSV is committed)
scripts/plot_results.py       turns results/results.csv into the table and charts (Heidtmann)
data/                         atl_arrivals.csv, plus a README with the source and columns
results/                      benchmark runs, results table and charts
docs/ai-use-log.md            our AI disclosure log
```
