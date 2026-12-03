# Seedsow FS console-only — why this build is safer

**Download:** https://github.com/slapah/seedsow-consoleonly-dist/releases/tag/v1.0

`seedsow-fs-consoleonly.tar.gz` · 28 MB · `sha256 b755cf944ebc9ba0dd7f7dd2849fc14b584045178baa25faa36e4c5fc8065c94`

> **Assumes you already have Seedsow in place:** a Switch 2 on fw 23.0.1 with
> **Seedsow Lullaby** (Demo or Full Game) installed and alula's seedsow launcher
> save loaded. This kit drives that existing setup — it does not install Seedsow
> or the launcher save for you.

A comparison of the **vendored, console-tested** console-only kit against the
published upstream (`main`), for anyone replicating the semi-untethered kaiHEN
chain on a Switch 2 (fw 23.0.1).

## The honest framing first

"Safer" needs a qualifier, so read this before the table.

The published `main` console-only path **never promotes on this hardware.** It
fetches the pristine upstream Lua modules at runtime, and those ship the
block-head-only scanner that finds **0 pointer candidates**. A chain that never
reaches the promotion write never does the one brick-risky thing — so it is
"safe" only in the sense that an unplugged saw is safe: it carries ~zero brick
risk **by never working.**

This build has the scanner fix, so it **does** promote. "It works" and "it does
the dangerous step" are the same moment. So this is not categorically safer than
upstream — it is the only version that actually fires, and among versions that
fire, it is meaningfully better guard-railed.

## Why it is safer (vs. any version that actually promotes)

| Guardrail (this build only) | Risk it removes |
|---|---|
| **Probe only — Button X** | Runs the race + pointer discovery, reports candidate counts, then **stops before promotion and writes nothing.** Validate that the scanner works on your console at **zero** brick risk before you ever arm the destructive chain. |
| **Anti-hang 90 s deadline** | The root-identity scan could previously wedge in a promoted-but-unverified state and force a manual power-off. It is now bounded by a 90 s budget; because that scan runs entirely **before any FS write**, a timeout (or the stop button) aborts cleanly and is reported as safe. |
| **Promote only** | Stops right after `fsp-srv` is PID=1, **before** RO replacement, the SD write, and kaiHEN. Isolates which stage fails without running the persistent steps. Enable with `upload.cjs --promote-only on`. |
| **Fail-closed cleanup + crash retire** | If per-attempt cleanup errors — or the launcher crashes mid-run — the kit treats retry as **unsafe** (force-off prompt) and retires grooming state, instead of silently continuing or flushing bad cache state to the save. |
| **Safety banner** | Every A/B/X run prints the active mode and the force-off rule up front. |

## The caveat that matters

None of these guardrails make **the promotion write itself** any safer. The core
exploit math is unchanged, and the deadline is only polled in the **pre-write**
window — it never interrupts a write. The actual destructive moment is exactly as
brick-risky here as in any working version.

What this build reduces is the **risk around** that moment:

- running the full destructive chain just to find out whether the scanner even works (use probe-only instead),
- a hang that strands you in a promoted-but-unverified state,
- retrying from an unsafe state after a cleanup error or crash.

## One-line summary for replication

Same core exploit, same brick risk at the moment of promotion — but wrapped so
you can **prove it will work before you arm it** (Button X, zero writes), and so
a failure **forces a clean power-off instead of a wedge.** Always run probe-only
(X) first; only arm the full chain (A/B) once it reports pointer discovery
verified.

> **Brick warning.** This exercises the FS exploit from inside the game process
> and can brick the console. Back up the launcher save to a second profile before
> installing, and use everything at your own risk.
