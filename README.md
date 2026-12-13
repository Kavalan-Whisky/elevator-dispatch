# 電梯派梯演算法比較 (elevator-dispatch)

Single-file educational simulation comparing elevator dispatch algorithms.
No external dependencies; open `index.html` in a browser.

## Model

Seeded Poisson passenger arrivals under four traffic patterns (up-peak,
down-peak, interfloor, lunch mix). The **same passenger stream** is served by
three dispatch strategies so results are directly comparable:

- **Collective control (SCAN)** — hall calls carry direction only; cars sweep
  in their current direction, stopping for same-direction calls, reversing at
  the extreme call. Assignment scores direction-aware travel distance.
- **Destination control** — passengers declare their destination floor;
  assignment minimises estimated passenger time obtained by mini-simulating
  each car serving its committed passengers plus the new one, minus a
  same-destination grouping bonus. Cars collect, then deliver in sweep order.
- **Nearest car** — call goes to the closest car; cars serve nearest stop
  first (no direction/destination awareness).

Cars have capacity, constant speed (2.5 m/s ÷ 3.2 m floor height) and fixed
door time per stop. Reported per algorithm: average/P95/max wait, average
travel and total time, waits over 60 s, stop count, distance travelled.
An animated shaft view runs the selected algorithm live.

Typical result at defaults (20 floors, 4 cars): destination control gives the
lowest total time and fewest stops in all patterns (grouping in up-peak,
sweep collection in down-peak); nearest car waits are decent but travel time
and P95 wait are worse.

## Caveats (also stated on-page)

- No acceleration profile (partly absorbed into fixed door time).
- Collective assignment is a simplification; vendor implementations differ.
- Passengers never renege or change destination; boarding is instantaneous
  within the door time.
- No zoning/parking strategies, express zones, or transfer floors.

Educational simulation only — not for real building elevator traffic design.

## Tests

`node ~/workspace/tests-tmp/test-elevator-dispatch.js` (jsdom; checks traffic
pattern generation, analytic single-passenger timing, all-served/capacity
invariants, SCAN/nearest/destination target selection incl. down-peak sweep
collection, and algorithm ordering at default settings).
Core model is exposed as `window.__app`.
