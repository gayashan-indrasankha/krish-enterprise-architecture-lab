# Order lab measurement evidence

These files contain the actual standard output of `node scripts/load.mjs` and observations from the four local experiments performed on 27 December 2026. The screenshots in the assignment report are browser screenshots of these captured console outputs.

The main runs use 200 requests and concurrency 10. The Stage 2 cold and warm runs share the cache, with stock reset before each run. Stages 3 and 4 measure HTTP acceptance separately from eventual stock decisions.

The JSON files record individual requests, cache inspection, status counts, the intentional Stage 3 dual-write failure, the Stage 4 outbox retry, duplicate delivery with unchanged stock, and the two-member consumer test. A dual-write order created during Stage 3 is deliberately retained as PENDING to demonstrate the bug.
