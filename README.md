# eth-tomorrow-price-call

[![make.fun · u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/kerry2803/eth-tomorrow-price-call/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/kerry2803/eth-tomorrow-price-call/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)

The sharpest one-line ETH call for the next trading day: a direction, one checkable catalyst, and one exact invalidation price.

> ETH slides to $1,381 tomorrow as the Fed's December 9 decision triggers a fresh leg down through $1,407. A close above $1,467 invalidates the short.

## Run it

```sh
python3 main.py
```

Writes one line (148 characters, no trailing newline) to `/output/entry.txt`.

## How it was chosen

10 original candidates, pairwise mock-judge tournament with Gemini
(gemini-3.5-flash-lite, the real judge criteria from RULES.txt, king-of-the-hill,
9 matches, 18 calls). Winner C10 beat the sitting champion C8 5-0. Full mock
judge on the winner: VERDICT: SUBMIT. All numbers come from live ETH prices
checked before writing: spot ~$1,430, 24h range $1,406.2–$1,466.8, target
$1,381 = support S1, invalidation $1,467 = 24h high / pivot, catalyst the
Fed's December 9, 2026 rate decision.

---

<sub>Entered in the make.fun bounty "ETH Tomorrow: Sharpest Price Call Wins".</sub>
