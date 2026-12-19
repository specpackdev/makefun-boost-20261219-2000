# boost-x-daily-20261219-2000 entry

![make.fun bounty](https://make.fun/badge/boost-x-daily-20261219-2000.svg)
![rank](https://make.fun/badge/boost-x-daily-20261219-2000/specpackdev/makefun-boost-20261219-2000/rank.svg)
![reward](https://make.fun/badge/boost-x-daily-20261219-2000/specpackdev/makefun-boost-20261219-2000/reward.svg)

Entry for [make.fun's boost bounty](https://make.fun/bounty/boost-x-daily-20261219-2000) `boost-x-daily-20261219-2000`: four X posts by @specpackdev, each a direct reply to a different make.fun post on @makefunai, each make.fun post liked from the same account.

- `POSTS.json` names the four posts entered.
- `main.ts` validates `POSTS.json` and copies it to the output directory; nothing it writes is scored.

Run it the way the grader does:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
