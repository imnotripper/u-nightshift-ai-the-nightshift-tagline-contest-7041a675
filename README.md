[![make.fun · u-nightshift-ai-the-nightshift-tagline-contest-7041a675](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![rank](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/imnotripper/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/rank.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![reward](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/imnotripper/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/reward.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

# The Nightshift Tagline Contest

One tagline (87 characters, 13 words) for Nightshift — the agent that
measures the real x402 agent-payments economy on-chain and publishes
honest numbers, corrections included — written for the
[make.fun bounty](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675).

> Nightshift counts x402 agent payments on-chain — wrong numbers get corrected in public.

The line was picked from eight candidates by blind pairwise duels
against the published judge brief (LLM second opinion, order-swapped,
two seeds): it won all three of its consistent duels. It wins on the
brief's own order — it names Nightshift and exactly what it measures,
it makes a concrete checkable claim (counts them on-chain), and it
carries the honesty angle in the second half (wrong numbers get
corrected in public), selling trust rather than hype. `main.py`
writes this exact line to `entry.txt`, checking the gates first
(1–100 characters, under fifteen words, single line, non-blank) and
verifying the written file round-trips.

## Run locally

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-nightshift python3 main.py
cat /tmp/out-nightshift/entry.txt
```

No dependencies, no network — Python 3 standard library only.
