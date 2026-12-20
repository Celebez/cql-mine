# Orien (ORN) mining daemon

Runs `orien mine` for the account below on GitHub Actions, continuously:

- `mine.yml` runs every 6 hours; each run mines ~5.5 hours (340 min cap, job timeout 350 min).
- `concurrency: {group: orien-mining, cancel-in-progress: true}` guarantees a new run always replaces the
  old one, so mining never stops and never overlaps.
- A lockfile in `$RUNNER_TEMP` guards against two miners on one runner.
- Public repo on purpose: standard GitHub-hosted runners are free (unlimited minutes) for public repos.
  Private repos get 2,000 minutes/month on Free, which a 24/7 miner would exhaust in ~2 days.

## Account

`66d2b5e32fb313882bf2322ba37851e7eeaaa21abb1c2788041974a1e2357138`

Check it with `orien balance <address>` (or the explorer at https://orien.network).

## Change the account or threads

Edit the `ACCOUNT` env in `mine.yml` (threads default to all cores: `--threads "$(nproc)"`).

## Notes

- Mining is RandomX, CPU-bound; a runner has ~2-4 cores, so hashrate is small but shares are real.
- Payouts land at each hourly checkpoint directly in the account, so the miner needs no wallet file.
