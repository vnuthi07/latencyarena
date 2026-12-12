# LatencyArena

An FPGA options repricer with a hardware risk gate, built by a team of four freshmen at HackUTD 2026 (24 hours, UT Dallas, Nov 2026). I owned the trading side: the quant backend, strategy, risk logic and the UART link.

A Terasic DE10-Lite (Intel MAX 10, 50 MHz) reprices a small option chain in fixed-point hardware on every underlying tick, using Greeks a laptop sends it every 100 ms. Every order then has to pass 15 hardware risk checks whose limits are compile-time constants, so no software can loosen them.

**Everything market-related is simulated.** This is a prototype. It didn't place at HackUTD, and it isn't meant to compete with real HFT latency. I'm continuing to build it.

## Architecture

```
Laptop: slow path (Python)                     DE10-Lite FPGA: fast path (SystemVerilog)

pricing model -> snapshot every 100 ms  --UART 1 Mbaud, framed + CRC-->  snapshot registers
  (theo, delta, gamma, vega per contract)                                     |
                                           underlying quote --> reprice (2nd-order Taylor)
                                                                              |
                                           edge = theo_new - ask  or  bid - theo_new
                                                                              |
heartbeat / hedge orders / kill  -------------------------------->  15-check risk gate
                                                                              |
software twin of the FPGA  <-------- status, orders, fills ---------  arming interlock
```

- **Fast path (FPGA):** on each quote, reprice every contract from the last snapshot with a second-order Taylor expansion in the spot move, compare with the quote, and fire if the edge clears the threshold and every check passes.
- **Slow path (laptop):** every 100 ms, compute a fresh snapshot (reference spot, theoretical value, vol-adjusted delta, gamma and vega per contract) and recentre the strikes.
- **Supervision:** the laptop sends heartbeats. The FPGA latches a trip if heartbeats stop, the feed breaks, or the kill switch fires.

## Fixed-point repricing

The chain is 8 contracts (4 calls and 4 puts across 4 strikes) plus the underlying. Spot is in sixteenths of a cent, option values in 1/256 of a tick.

```
p1       = round(delta_adj * dS  >> 12)              delta term
g1       = sat(round(gamma_c * dS >> 11))            change in delta
p2       = round(g1 * dS >> 13)                      gamma term, includes the 1/2
theo_new = sat(theo_0 + p1 + p2, 0, 2^18 - 1)
```

Rounding is round-half-up and every intermediate saturates. Delta is vol-aware: it includes the vega times the slope of a quadratic smile in log-moneyness, with a parameter that moves between sticky-strike and sticky-moneyness behaviour.

The size-weighted microprice needs a division, and the MAX 10 design avoids a divider by using a reciprocal lookup table (8,191 entries, 20 bits each). The table was widened from 16 to 20 bits after the 16-bit version reached 0.09 cents of error at a 2-tick spread. At 20 bits the error stays under 0.035 cents at 1–2 tick spreads.

A Python golden model is the bit-exact reference for the RTL. Test vectors generated from it are replayed against the gate in a Questa testbench.

**A known limitation, documented:** because the delta and gamma terms are rounded separately, the repriced value of a far out-of-the-money call can dip by exactly one least-significant bit near the jump limit on a stale strike grid. It reproduces bit-for-bit in the RTL, and per-snapshot strike recentring prevents it.

## The hardware risk gate

The lowest failing check sets the reason code.

| # | Check | Behaviour |
|---|---|---|
| R01 | Stale snapshot (older than 250 ms) | Block |
| R02 | Snapshot and feed out of sequence | Block |
| R03 | Feed integrity: gap, repeat or bad checksum | Latching trip |
| R04 | Jump guard: spot moved too far from the snapshot | Block until a new snapshot |
| R05 | Quote sanity: positive bid, ask above bid, spread at most 20 ticks, sizes present | Reject |
| R06 | Price band around theoretical value | Reject |
| R07 | Max order size | Reject |
| R08 | Max position per contract, pending orders included | Reject |
| R09 | Net delta after the fill | Reject |
| R10 | Net gamma after the fill | Reject |
| R11 | Net vega after the fill | Reject |
| R12 | Order rate: per event and a token bucket | Reject |
| R13 | Drawdown on mark-to-model equity | Latching trip |
| R14 | Heartbeat lost for 150 ms | Latching trip |
| R15 | Manual kill, by pin or by message | Latching trip |

Reduce-only orders skip the checks that can't make risk worse, but the hardware decides what counts as reduce-only from the sign of the position change. It never trusts a flag from the sender.

**Arming.** Every order is rejected at power-up. Trading starts only once the book has seen all 9 instruments, a valid snapshot is committed, at least 2 heartbeats have arrived, no trip is latched, and the ARM switch is flipped from low to high after all of that. Powering on with the switch already up does nothing.

## Around the hardware

- **Software twin:** a Python emulation of the FPGA's framing, repricing and gate, plus a recorded-replay mode, so the whole stack runs without the board. It was the planned fallback if the hardware failed on the day.
- **Monitoring agent:** a teammate built an NVIDIA Nemotron-based agent that watches for a halted gate, a stale feed or drawdown and drafts fix proposals.
- **Second scenario:** the same supervision loop also runs a disaster-response scenario for State Farm's "The Worst Day, at Scale" track.

## Team

Four freshmen. I wrote the quant backend, strategy, risk logic and UART protocol. Teammates built the frontend and the Nemotron agent, and the hardware I/O (LED matrix, buzzers, shock and kill buttons).

## Stack

SystemVerilog, Intel Quartus Prime, Questa, Python, pytest.

## Status

Ongoing. The source isn't public yet. Next steps are measuring real tick-to-order latency on the board and moving from simulated to real market data.
