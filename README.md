# recap-cli

Search and download federal court records from the free [RECAP archive](https://www.courtlistener.com/recap/) (CourtListener / Free Law Project) — from your terminal.

Single Python file, standard library only. Python 3.8+.

## Install

```sh
git clone https://github.com/NPCmillionaire/recap-cli.git
ln -s "$PWD/recap-cli/recap" ~/.local/bin/recap   # or anywhere on your PATH
```

## Auth

CourtListener's API needs a free token: sign in → **Profile → API**.

```sh
recap token                          # macOS: stores it in Keychain
export COURTLISTENER_TOKEN=xxxx      # or use an env var (any OS)
```

## Usage

```sh
recap search "Sam Bankman-Fried" --court nysd              # find cases
recap search "insider trading" --docs --after 2025-01-01   # full-text search inside filings
recap docket 67563532                                      # case details
recap entries 67563532 --free                              # list filings (✓ free / $ pacer)
recap get 412345678 412345679 -o ./case                    # download free PDFs
recap open 67563532                                        # open in browser
```

- Every command accepts `--json` for piping into `jq`.
- Docket arguments accept an ID or a CourtListener docket URL.
- Court IDs are CourtListener's (`nysd`, `dcd`, `cand`, …); pass several space-separated.

## Notes

- `get` only downloads documents already in RECAP. Anything else is PACER-only — install the [RECAP browser extension](https://free.law/recap/) so the docs you buy on PACER get shared back to the archive.
- The docket-entries API may be restricted to approved accounts; if so, `entries` falls back to search-indexed documents and says so.
- Respect CourtListener's [API terms](https://www.courtlistener.com/help/api/) and rate limits (5,000 req/hr).

## License

MIT
