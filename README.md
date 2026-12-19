# boost-x-daily-20261219-2000 entry

Entry for make.fun's boost bounty `boost-x-daily-20261219-2000`.

- `POSTS.json` names the four X posts entered (all from @specpackdev, each a direct reply to a different make.fun post, each make.fun post liked from the same account).
- `main.ts` copies `POSTS.json` to the output directory and exits 0; nothing it writes is scored.

Run it the way the grader does:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
