## Goal

Square-1 puzzle's optimal solver.

Ideal for Apps using Python web frameworks (e.g. Django/Flask) and trying to build a SQ-1 solver.

Reference of the C++ code: https://github.com/qqwref/sq1opt/blob/master/README.md.

## Guidance for developers

For the first time, the solver will cold start and compute some intermediate tables and materialize to dat files. But starting from the first time, the solver will warm start and load information from those dat files directly to save computation. So you should expect some delay when you run this program for the first time.

On your hosted server, these dat table should be uploaded so the computation is faster.

Another optimization is PositionSolver needs to be initialized once which takes a long time, but it can take subsequent calls quickly.

Even with those optimizations, solving a single case takes more than 10 seconds when it involves parity. So I recommend not to host a synchronous solver with this program, but rather use it to batch generate algorithms for many cases as an async process without strict SLO requirement, e.g. when you build a trainer of algorithm set, you may use this solver to generate scrambles for those cases.

You may also serve this as a SQ-1 explorer online, but warn the users on the potential slowness.

## Guidance for users

Usage:
python jaap.py A1B2C3D45E6F7G8H-

A1B2C3D45E6F7G8H- is the solved position. Letters represent corners, numbers the edges, starting from the front seam clockwise around the top layer and
then clockwise around the bottom layer. Optionally, the middle layer is denoted by a - for a square and / for kite shape.

So the solved state looks like:
Top Layer

```
--------------
| \       /  |
|B \  2  / C |
|___\   /____|
| 1        3 |
|___/   \____|
|A /  4  \ D |
| /       \  |
--------------
```

Bottom Layer
```
--------------
| \       /  |
|H \  5  / E |
|___\   /____|
| 8        6 |
|___/   \____|
|G /  7  \ F |
| /       \  |
--------------
```

e.g.
python jaap.py A1B2C4D38E6F7G5H-
Solves the parity:
python jaap.py A1B2C4D35E6F7G8H/

## Future plan

- Handle flag parsing and behavior.
- Partial solution not supported.

## Appendix

Credits to ChatGPT which did all the translation work.

