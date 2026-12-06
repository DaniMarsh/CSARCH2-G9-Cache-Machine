# CSARCH2 Cache Memory Simulator (Machine 9)

Authors (S05):\
Crisologo, Paul Martin Ryan\
Del Rosario, Ralph Andrei\
Gregorio, John Marc\
Marquez, James Benedict

Interactive client-side simulator comparing **8-Way Block Set Associative (BSA) + LRU** vs. **8-Way BSA + MRU** cache replacement policies over a 1024-block main memory (timing equations: `Non-Load-Through` vs. `Load-Through`).

> **Video Walkthrough:** [https://www.youtube.com/watch?v=CfiriFC2TwA]

---

## Live Deployment

- **Vercel:** [https://csarch2-g9-cache-machine.vercel.app](https://csarch2-g9-cache-machine.vercel.app)

## Prerequisites

- **Node.js** 18+ (20 LTS recommended)
- **npm** (bundled with Node.js)

## Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/DaniMarsh/CSARCH2-G9-Cache-Machine.git
   cd CSARCH2-G9-Cache-Machine
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   Open the local URL printed by Vite (default: `http://localhost:5173`).

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server with hot reload |
| `npm test` | Run all Vitest unit tests (`src/engine/simulator.test.ts`) |
| `npm run test:watch` | Run unit tests in interactive watch mode |
| `npm run build` | Type-check (`tsc -b`) and build the production bundle into `dist/` |
| `npm run preview` | Serve the production `dist/` build locally (`http://localhost:4173`) |

## Keyboard Shortcuts (Step-by-Step Mode)

| Key | Action |
|---|---|
| `Space` | Play / Pause animated trace |
| `←` / `→` | Step backward / forward |
| `R` | Reset to Step 0 |
| `P` | Toggle Presentation Mode |

## Features

- Configurable **Block Size (`B >= 2`)**, **Cache Blocks (`n >= 8`)**, **Read Policy (`Non-Load-Through` / `Load-Through`)**, and **`Tc` / `Tm`** access times.
- Built-in **Sequential (`2n×2`)**, **Mid-Repeat**, seeded **Random (64 accesses)**, and validated **Custom** memory block sequences (`0–1023`).
- Side-by-side 8-Way BSA cache matrices, unified 7-metric LRU vs. MRU performance ledger, monochrome dimensional architecture diagrams (`DWG-01` & `DWG-02`), and downloadable `.txt` execution trace log.

---

## System Specifications & Parameters (Machine 9)

### Hardware & Policy Configuration

| Parameter | Specification |
|---|---|
| **Machine Configuration** | **Machine 9:** 8-Way Block Set Associative (`LRU` vs. `MRU`) |
| **Main Memory Size** | Fixed at **1024 blocks** (indices `0–1023`) |
| **Associativity** | Fixed at **8 ways per set** (`S = n / 8` sets; empty ways fill sequentially `Way 0 → Way 7`) |
| **Block Size (`B`)** | Parameterized power of 2, minimum `2` words (`2, 4, 8, 16, 32, 64`; default `16` words) |
| **Cache Blocks (`n`)** | Parameterized power of 2 (`8, 16, 32, 64, 128`; default `16` blocks) *(Note: 8-Way BSA requires `n >= 8` so that `S = n / 8 >= 1` set)* |
| **Read Miss Policy** | Parameterized: `Non-Load-Through` (default) or `Load-Through` |
| **Access Timings** | Parameterized `Tc` (default `1 ns`) and `Tm` (default `10 ns`) |
| **Replacement Tie-Breaking** | Age counter increments by `1` on every access (`1, 2, 3, ...`); **LRU** evicts smallest age, **MRU** evicts largest age |

### Address Bit Partitioning (`TAG | SET | WORD`)

For any block size `B` and cache size `n` (`S = n / 8` sets):

- **Total Address Bits (`A`):** $\log_2(1024 \times B)$
- **Word Offset Bits (`W`):** $\log_2(B)$
- **Set Index Bits (`S_bits`):** $\log_2(n / 8)$, with $\text{Set} = \text{Block} \bmod S$
- **Tag Bits (`T`):** $A - S_{\text{bits}} - W$, with $\text{Tag} = \lfloor \text{Block} / S \rfloor$

### Timing Equations

- **Non-Load-Through** (entire block transferred to cache before forwarding word to CPU):
  - Miss Penalty: $M = T_c + (B \times T_m) + T_c$
  - Average Memory Access Time: $\text{AMAT} = h \cdot T_c + (1 - h) \cdot M$
  - Total Memory Access Time: $(\text{Hits} \times B \times T_c) + (\text{Misses} \times B \times (T_m + T_c)) + (\text{Misses} \times T_c)$
- **Load-Through** (requested word forwarded immediately to CPU while block loads):
  - Miss Penalty: $M = T_c + T_m$
  - Average Memory Access Time: $\text{AMAT} = h \cdot T_c + (1 - h) \cdot M$
  - Total Memory Access Time: $(\text{Hits} \times B \times T_c) + (\text{Misses} \times (T_c + B \times T_m))$

---

## LRU vs. MRU Comparative Analysis

All three required test cases were evaluated at the recommended baseline configuration:
**`B = 16` words**, **`n = 16` cache blocks** (`2 sets × 8 ways`, `14-bit` address: `Tag = 9b`, `Set = 1b`, `Word = 4b`), **`Tc = 1 ns`**, **`Tm = 10 ns`**.

### Summary Comparison Across Test Cases (`Non-Load-Through`, `M = 162.00 ns`)

| Test Case | Accesses | LRU Hits / Misses | LRU Hit Rate | LRU AMAT | MRU Hits / Misses | MRU Hit Rate | MRU AMAT | Winner |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **Sequential (`2n × 2`)** | 64 | `0 / 64` | `0.00%` | `162.00 ns` | `16 / 48` | `25.00%` | `121.75 ns` | **MRU** (`+25.00 pp`, `-40.25 ns`) |
| **Mid-Repeat** | 160 | `16 / 144` | `10.00%` | `145.90 ns` | `74 / 86` | `46.25%` | `87.54 ns` | **MRU** (`+36.25 pp`, `-58.36 ns`) |
| **Random (`Seed 202609`)** | 64 | `0 / 64` | `0.00%` | `162.00 ns` | `0 / 64` | `0.00%` | `162.00 ns` | **Tie** (`0.00 ns`) |

---

### Test Case 1: Sequential Sequence (`2n × 2` = `64` Accesses)

**Pattern:** `[0..31, 0..31]` (accesses `2n = 32` blocks in ascending order, repeated twice).

| Metric | LRU (Non-Load-Through) | MRU (Non-Load-Through) | LRU (Load-Through) | MRU (Load-Through) |
|---|---:|---:|---:|---:|
| **Total Memory Access Count** | `64` | `64` | `64` | `64` |
| **Cache Hit Count** | `0` | `16` | `0` | `16` |
| **Cache Miss Count** | `64` | `48` | `64` | `48` |
| **Cache Hit Rate** | `0.00%` | `25.00%` | `0.00%` | `25.00%` |
| **Cache Miss Rate** | `100.00%` | `75.00%` | `100.00%` | `75.00%` |
| **Average Memory Access Time (AMAT)** | `162.00 ns` | `121.75 ns` | `11.00 ns` | `8.50 ns` |
| **Total Memory Access Time** | `11,328.00 ns` | `8,752.00 ns` | `10,304.00 ns` | `7,984.00 ns` |

**Analysis:**
- **Why LRU thrashes (`0.00%` hit rate):** With `n = 16` blocks (`8` ways per set), pass 1 accesses `32` blocks (`16` per set). Once a set fills at Step 16, every subsequent miss under LRU evicts the oldest block—which, in a looping sequential scan, is the exact block needed earliest on the next pass. As a result, `B0..B15` are pushed out by `B16..B31`, and when pass 2 restarts at `B0`, `B0..B15` push out `B16..B31` again, yielding **0 hits**.
- **Why MRU retains `25.00%` hits (`16` hits):** At Step 17 (Block `16`, Set `0`), MRU evicts the *most recently used* way (`B14` in `Way 7`, age `15`) rather than `B0`, leaving `B0..B13` pinned in `Ways 0–6` of Sets `0` and `1`. After pass 1 finishes, each set holds its earliest `7` blocks (`B0..B13`) plus the final block loaded (`B30` and `B31`), giving `14` hits on `B0..B13` plus `2` hits on `B30–B31` during pass 2 (`16` hits total; final settled state `B0..B11` and `B28..B31`), lowering AMAT by `40.25 ns` (Non-Load-Through) / `2.50 ns` (Load-Through).

---

### Test Case 2: Mid-Repeat Sequence (`160` Accesses)

**Pattern:** `[0..15]`, `[0..31]` twice, `[15..0]`, `[31..0]` twice (`10n = 160` accesses).

| Metric | LRU (Non-Load-Through) | MRU (Non-Load-Through) | LRU (Load-Through) | MRU (Load-Through) |
|---|---:|---:|---:|---:|
| **Total Memory Access Count** | `160` | `160` | `160` | `160` |
| **Cache Hit Count** | `16` | `74` | `16` | `74` |
| **Cache Miss Count** | `144` | `86` | `144` | `86` |
| **Cache Hit Rate** | `10.00%` | `46.25%` | `10.00%` | `46.25%` |
| **Cache Miss Rate** | `90.00%` | `53.75%` | `90.00%` | `53.75%` |
| **Average Memory Access Time (AMAT)** | `145.90 ns` | `87.54 ns` | `10.00 ns` | `6.38 ns` |
| **Total Memory Access Time** | `25,744.00 ns` | `16,406.00 ns` | `23,440.00 ns` | `15,030.00 ns` |

**Analysis:**
- **Initial warm-up (`Steps 1–32`):** Both LRU and MRU load `0..15` cleanly (`16` cold misses) and score `16` immediate hits when `0..31` starts (`Steps 17–32`).
- **Divergence during the `2n` loop and reversal (`Steps 33–160`):**
  - **LRU (`16` total hits, `10.00%`):** After `Step 32`, every `32`-block ascending pass overflows the `16`-block cache, so LRU evicts `0..15` before the second ascending pass and never catches up—even when the pattern reverses (`[15..0]` and `[31..0] × 2`), every single access after `Step 32` misses (`144` misses total).
  - **MRU (`74` total hits, `46.25%`):** By only churning the newest way (`Way 7`) during the ascending `2n` passes, MRU keeps earlier blocks resident in `Ways 0–6`. When the sequence reverses at `Step 81` (`[15..0]` and `[31..0] × 2`), MRU immediately hits on `B11` onward (`Step 85+`, where LRU still evicts) and continues hitting across the reversed passes, cutting Total Access Time by **`9,338.00 ns` (`-36.27%`)** under Non-Load-Through.

---

### Test Case 3: Random Sequence (`64` Accesses, Seed `202609`)

**Pattern:** `64` pseudorandom block accesses across `[0, 1023]` (reproducible Mulberry32 PRNG, initial seed `202609`).

| Metric | LRU (Non-Load-Through) | MRU (Non-Load-Through) | LRU (Load-Through) | MRU (Load-Through) |
|---|---:|---:|---:|---:|
| **Total Memory Access Count** | `64` | `64` | `64` | `64` |
| **Cache Hit Count** | `0` | `0` | `0` | `0` |
| **Cache Miss Count** | `64` | `64` | `64` | `64` |
| **Cache Hit Rate** | `0.00%` | `0.00%` | `0.00%` | `0.00%` |
| **Cache Miss Rate** | `100.00%` | `100.00%` | `100.00%` | `100.00%` |
| **Average Memory Access Time (AMAT)** | `162.00 ns` | `162.00 ns` | `11.00 ns` | `11.00 ns` |
| **Total Memory Access Time** | `11,328.00 ns` | `11,328.00 ns` | `10,304.00 ns` | `10,304.00 ns` |

**Analysis:**
- With `1024` possible memory blocks and only `64` uniformly distributed accesses (`6.25%` of main memory), temporal locality is virtually absent. Under Seed `202609`, no block repeats while resident in either set, so **LRU and MRU tie identically** at `0` hits (`AMAT = M`). Even when different random seeds produce occasional birthday collisions, the sparse access distribution means neither LRU nor MRU holds a consistent structural advantage.

---

### Key Takeaways (Policy & Read-Miss Mode)

1. **When MRU Outperforms LRU:** For cyclic or back-and-forth workloads whose working set exceeds cache capacity (`n < working set <= 2n`, as in **Sequential** and **Mid-Repeat**), LRU suffers from scan thrashing by evicting blocks needed soonest on the next pass, whereas MRU preserves a stable subset of blocks across loops.
2. **When Both Policies Perform Similarly:** On uniform random streams with little temporal reuse (**Random 64**), hit rates remain near `0%` regardless of replacement policy.
3. **Impact of `Load-Through` vs. `Non-Load-Through`:** Switching to `Load-Through` does not change hit/miss counts, but reduces Miss Penalty from `2Tc + B·Tm` (`162.00 ns` at `B = 16, Tc = 1, Tm = 10`) to `Tc + Tm` (`11.00 ns`), cutting AMAT by over **93%** while also lowering Total Memory Access Time (`11,328 ns → 10,304 ns` for `0` hits; `8,752 ns → 7,984 ns` for MRU Sequential).

---

## Test & Edge Case Screenshots

All full-page screenshots in [`screenshots/`](screenshots/) capture the **Configuration Panel**, **Cache Memory Matrices**, **7-Metric Comparison Ledger**, **Architecture Drawings (`DWG-01` & `DWG-02`)**, and **Execution Trace Log**:

| # | Case | Configuration | What It Verifies | Screenshot |
|---|---|---|---|---|
| 1 | **Sequential (`2n×2`) — Final Snapshot** | `B=16, n=16, NLT, Tc=1, Tm=10` | LRU thrashing (`0%`) vs. MRU retention (`25%`) | [01-sequential-snapshot.png](screenshots/01-sequential-snapshot.png) |
| 2 | **Sequential (`2n×2`) — Step-by-Step (`17/64`)** | `B=16, n=16, NLT, Tc=1, Tm=10` | First policy divergence (`LRU evicts 0` vs. `MRU evicts 14`) | [02-sequential-step-diverge.png](screenshots/02-sequential-step-diverge.png) |
| 3 | **Mid-Repeat (`160`) — Final Snapshot** | `B=16, n=16, NLT, Tc=1, Tm=10` | MRU (`46.25%`) outperforming LRU (`10.00%`) | [03-mid-repeat-snapshot.png](screenshots/03-mid-repeat-snapshot.png) |
| 4 | **Mid-Repeat (`160`) — Step-by-Step (`85/160`)** | `B=16, n=16, NLT, Tc=1, Tm=10` | Reversal contrast: `LRU MISS · EVICT 21` vs. `MRU HIT (B11)` | [04-mid-repeat-step-diverge.png](screenshots/04-mid-repeat-step-diverge.png) |
| 5 | **Random (`64`, Seed `202609`) — Final Snapshot** | `B=16, n=16, NLT, Tc=1, Tm=10` | Zero-locality random stream (`0%` tie for LRU & MRU) | [05-random-snapshot.png](screenshots/05-random-snapshot.png) |
| 6 | **Load-Through Policy (`Sequential`)** | `B=16, n=16, LT, Tc=1, Tm=10` | Lower `M = 11.00 ns`, `AMAT`, and active bypass path on `DWG-01` | [06-load-through-sequential.png](screenshots/06-load-through-sequential.png) |
| 7 | **Scaled Multi-Set & Custom Timings** | `B=64, n=32, LT, Tc=2, Tm=20` | `4 sets × 8 ways`, `16b` address (`T:8 / S:2 / W:6`) | [07-scaled-geometry-timings.png](screenshots/07-scaled-geometry-timings.png) |
| 8 | **Edge: Minimum Geometry (`0` Set Bits)** | `B=2, n=8, NLT, Tc=1, Tm=10` | `1 set × 8 ways`, `Set = 0b` (`11b` address) | [08-edge-min-geometry.png](screenshots/08-edge-min-geometry.png) |
| 9 | **Edge: Direct Eviction Contrast (`Step 10/10`)** | `B=16, n=8, NLT, Custom: 0..7,0,8` | `LRU` evicts `B1 (age 2)` vs. `MRU` evicts `B0 (age 9)` | [09-edge-eviction-contrast.png](screenshots/09-edge-eviction-contrast.png) |
| 10 | **Edge: Main Memory Boundaries (`0` & `1023`)** | `B=16, n=8, NLT, Custom: 0,1023,0,1023` | Max block index `1023` (`TAG = 1023`, `10` ones) hits in `Way 1` | [10-edge-mm-boundaries.png](screenshots/10-edge-mm-boundaries.png) |
| 11 | **Edge: Out-of-Range Validation Guard** | `B=16, n=8, Custom: 1024` | Rejects `1024` (`0–1023` allowed) and preserves last valid trace | [11-edge-invalid-input.png](screenshots/11-edge-invalid-input.png) |