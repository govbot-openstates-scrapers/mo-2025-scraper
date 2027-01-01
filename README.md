# Missouri legislature: 2025 Regular Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of one OpenStates scrape of this finished
session, run on 2026-12-10, after the session had ended. It is not the data most people want: **for the bills
and votes, use [`govbot-archive/mo-2025`](https://github.com/govbot-archive/mo-2025)**, which was corrected from
this scrape on 2027-01-01. Its README lists what is missing; its
[PROVENANCE.md](https://github.com/govbot-archive/mo-2025/blob/HEAD/PROVENANCE.md) says how the correction was made.

## What this repo is
- The scrape: OpenStates' `mo` scraper, session `2025`, on Govbot's home runner (Ida), finished 2026-12-10
  15:01 UTC. Its files were committed here on 2027-01-01, in commit
  [`2ccefdce`](https://github.com/govbot-openstates-scrapers/mo-2025-scraper/tree/2ccefdce294ab283af95f309528d160dff0784f9).
- This repo's own two runs failed: [47989472678](https://github.com/govbot-openstates-scrapers/mo-2025-scraper/actions/runs/47989472678)
  (2026-12-08) and [48923207450](https://github.com/govbot-openstates-scrapers/mo-2025-scraper/actions/runs/48923207450)
  (2026-12-12). The Missouri House's 2025 bill list no longer loads, so this may be the only copy of the House side.
- Its workflows were removed on 2027-01-01; they stay in the git history.
- Kept as the source of the archive's correction, so it can be checked or redone.

## Layout
- `_data/mo/`: the scraper's JSON files, as OpenStates wrote them (3,995 files: one per bill, vote event and so on).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
