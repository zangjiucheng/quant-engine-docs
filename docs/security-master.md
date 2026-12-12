# Security master snapshot contract

A security master snapshot records which security each row of equity data belongs to. It holds
the ticker and vendor ids that named the security over time, how each listing ended, and the
corporate actions and index memberships the security had. `tools/qe-secmaster-check.py` checks
a snapshot against this page.

The contract does not depend on any vendor. Each vendor maps into it through a mapping file under
`tools/secmaster_mappings/`. See [Source mappings](#source-mappings).

Status: the contract and validator exist, in two versions (see [Versions](#versions)). Vendor coverage candidates have been built for
T113.6; they are not accepted engine inputs. The T113.7 publication boundary below can seal an
already converted, valid candidate. Vendor mapping and reconciliation remain separate work.

## Snapshot layout

A snapshot is one directory under a snapshot root. Its name is the `snapshot_id`.

```
<snapshot root>/<snapshot_id>/
	manifest.json
	securities.csv
	identifiers.csv
	listings.csv
	corporate_actions.csv
	memberships.csv
	bars/...          zero or more bars files
	...               vendor_reference, raw and reconciliation_report files
```

The snapshot root is a parameter. Vendor bytes that may not be redistributed stay outside the
repository, for example in `~/Documents/quant-research/data/secmaster/`. The repository holds
a pinned copy of each `manifest.json`. That copy names every file with its sha256, so it fixes
the snapshot's bytes without containing them.

Check a snapshot by passing the pinned manifest and the root:

```bash
tools/qe-secmaster-check.py path/to/<snapshot_id>.json --root ~/Documents/quant-research/data/secmaster
```

The exit status is 0 when no rule has a finding, 1 when some rule has one, and 2 when the
input cannot be read as this contract.

### Sealing a prepared snapshot

`tools/qe-secmaster-seal.py` validates a prepared snapshot, copies its declared files into a
private staging directory, checks the copied bytes again and publishes it under a new id:

```bash
python3 tools/qe-secmaster-seal.py path/to/source-manifest.json \
    --source-root path/to/prepared-snapshots \
    --root path/to/licensed-snapshots --snapshot-id reviewed-snapshot-id
```

The root contains `<snapshot_id>/` and a byte-identical `manifests/<snapshot_id>.json`.
Retain that manifest outside the raw archive to pin the bytes being reviewed. Neither an
existing snapshot directory nor an existing pin is overwritten. Concurrent publishers share
a root lock. Hash, shape, missing-file and contract findings refuse publication, without an
override. The source `as_of`, file hashes and vendor provenance are preserved.

A failed copy or directory commit does not publish the staged directory. A process crash
between pin creation and directory publication can leave an orphan pin; readers refuse its
missing directory, and a repeat publication refuses to replace the pin. Recovery requires
an explicit review of that failed attempt. The tool never repairs it by overwriting evidence.

This seals structure and provenance. It does not map a vendor, persist the security-id registry,
fix corporate actions, establish total returns, or admit a snapshot to a strategy. CRSP bytes
remain in the approved private storage root; this command creates no remote archive.

## Manifest

`manifest.json` is a JSON object with these fields.

| field | meaning |
|---|---|
| `schema` | `qe-secmaster-snapshot/2`, or `qe-secmaster-snapshot/1` for a snapshot written before it |
| `snapshot_id` | the directory name: lowercase letters, digits, `.`, `_` and `-` |
| `as_of` | `YYYY-MM-DD`. Derived series are anchored here, never at the current date. Outcome groups are measured on this date |
| `created_utc` | ISO-8601 time the snapshot was written |
| `sources[]` | `{name, terms_ref, retrieved_utc, mapping, redistributable}`. Every row's `source` names one of these. `mapping` names the mapping file's `mapping` id |
| `membership_window_start` | `/2`, optional. `YYYY-MM-DD`: the first session any membership in this snapshot can have. See [Versions](#versions) |
| `files[]` | `{path, role, sha256, bytes, rows, basis}`. `path` is relative to the snapshot directory. `rows` counts data rows without the header and is required for CSV roles. `basis` is required for `bars` and `vendor_reference` |

File roles:

- `securities`, `identifiers`, `listings`, `corporate_actions`, `memberships`: exactly one file each.
- `bars`: any number of files. The validator checks the header. It does not parse the rows.
- `vendor_reference`: a vendor's own derived series, such as its returns or adjustment
  factors. Nothing reads one as a fact. T113.8 checks its own derivations against it.
- `raw`: vendor extracts kept for provenance.
- `reconciliation_report`: the builder's record of what it could not map.

## Tables

All tables are UTF-8 CSV with a header row that lists the columns in the order below. An empty
cell is null. Dates are `YYYY-MM-DD` session dates. Validity windows are closed: both ends are
included. A null start means the window started before the source's coverage. A null end means
the window is still open.

Column types: `id` is an opaque string, `text` is free text, `date` is `YYYY-MM-DD`, `int` is
a base-10 integer, `float` is a finite decimal, and `enum:<name>` takes one value from the
[enumerations](#enumerations).

### `securities.csv`

One row per security. A `security_id` is QE's own opaque id. It is never reused, and it never
encodes a vendor id.

| column | type | required | meaning |
|---|---|---|---|
| `security_id` | `id` | yes | primary key |
| `name` | `text` | yes | display name; not an identifier |
| `share_class` | `text` | no | for example `A` or `C` |
| `source` | `text` | yes | a manifest source name |
| `source_record` | `text` | no | the source's key for the record this row came from |

### `identifiers.csv`

One row per identifier value per validity window. A ticker that changes is two rows. A recycled
ticker is two rows on two securities whose windows do not meet.

| column | type | required | meaning |
|---|---|---|---|
| `security_id` | `id` | yes | the security the identifier names |
| `kind` | `enum:identifier_kind` | yes | `cik` and `vendor_issuer_id` name the issuer, which several share classes can share |
| `namespace` | `text` | no | required for `vendor_security_id` and `vendor_issuer_id`, for example `crsp.permno` |
| `venue` | `text` | no | ISO 10383 MIC for a ticker, for example `XNYS` |
| `value` | `text` | yes | as the source spells it |
| `valid_from` | `date` | no | first day the value named the security |
| `valid_to` | `date` | no | last day the value named the security |
| `source` | `text` | yes | a manifest source name |
| `source_record` | `text` | no | the source's key for the record |

### `listings.csv`

One row per period of trading on one exchange. A move to another exchange ends one listing with
`transferred` and starts the next one. Over-the-counter quoting after a delisting is not a
listing. Record its ticker in `identifiers.csv` only.

| column | type | required | meaning |
|---|---|---|---|
| `security_id` | `id` | yes | |
| `venue` | `text` | yes | ISO 10383 MIC |
| `first_session` | `date` | no | first session on this venue |
| `last_session` | `date` | no | last session; null while the listing is open |
| `end_kind` | `enum:end_kind` | no | how the listing ended |
| `delisting_return_status` | `enum:delisting_return_status` | no | `measured`, `missing` or `not_applicable` |
| `delisting_return` | `float` | no | return from the last price to the delisting value; `0` is a measured zero |
| `delisting_return_reason` | `text` | no | why there is no return |
| `delisting_valuation_session` | `date` | no | `/2`: the session the terminal value refers to. It can follow `last_session` |
| `delisting_posted_session` | `date` | no | `/2`: the session the source posts the measured delisting return on. Not a bar, not a tradable session, not cash, and not when the value first became known |
| `acquirer_security_id` | `id` | no | the acquirer, for `acquired_stock` and `acquired_mixed` |
| `consideration_detail` | `text` | no | what holders received, for a reader |
| `source` | `text` | yes | |
| `source_record` | `text` | no | |

### `corporate_actions.csv`

Ticker changes are not actions. The ticker windows in `identifiers.csv` already record them, and
a second record could disagree with the first. Delistings are not actions either. The listing
row records them.

| column | type | required | meaning |
|---|---|---|---|
| `security_id` | `id` | yes | the security the action applies to |
| `kind` | `enum:action_kind` | yes | |
| `ex_session` | `date` | yes | first session the action is in effect |
| `announced_at_ns` | `int` | no | when the action became known, in ns since the Unix epoch |
| `ratio` | `float` | no | new shares per old share for `split` and `stock_dividend`. Counterparty shares per share for `spinoff` |
| `amount` | `float` | no | cash per share |
| `currency` | `text` | no | ISO 4217 code for `amount` |
| `counterparty_security_id` | `id` | no | the other security in a `spinoff`, `merger` or `share_class_split` |
| `detail` | `text` | no | for a reader |
| `source` | `text` | yes | |
| `source_record` | `text` | no | |

### `memberships.csv`

One row per continuous period in an index.

| column | type | required | meaning |
|---|---|---|---|
| `index` | `text` | yes | for example `sp500` |
| `security_id` | `id` | yes | |
| `effective_from` | `date` | yes | first session as a member. On a row clipped to the membership window, the window |
| `effective_to` | `date` | no | last session as a member. On a row whose end was normalized, the normalized end |
| `source_effective_from` | `date` | no | `/2`: on a row whose start was clipped, the start the source gave |
| `source_effective_to` | `date` | no | `/2`: on a row whose end was normalized, the end the source gave |
| `start_normalization` | `enum:membership_start_normalization` | no | `/2`: why `effective_from` differs from the source |
| `end_normalization` | `enum:membership_end_normalization` | no | `/2`: why `effective_to` differs from the source |
| `date_basis` | `enum:date_basis` | yes | `effective`: the dates are the real change dates. `observed`: the dates are observations, and the real change lies between neighbouring observations |
| `announced_at_ns` | `int` | no | when the change was announced |
| `source` | `text` | yes | |
| `source_record` | `text` | no | |

### `bars.csv`

As-traded daily bars. Each bars file has this header. Its manifest entry must say
`basis: as_traded`.

| column | type | required | meaning |
|---|---|---|---|
| `security_id` | `id` | yes | |
| `session` | `date` | yes | |
| `open` | `float` | no | |
| `high` | `float` | no | |
| `low` | `float` | no | |
| `close` | `float` | no | |
| `close_kind` | `enum:close_kind` | no | `trade`, or `quote_midpoint` when there was no trade |
| `volume` | `float` | no | shares |
| `available_at_ns` | `int` | no | when the bar became known; null where no exchange calendar covers the session |

## Enumerations

- `identifier_kind`: `ticker`, `cusip`, `isin`, `figi`, `conid`, `vendor_security_id`, `cik`, `vendor_issuer_id`
- `end_kind`: `acquired_cash`, `acquired_stock`, `acquired_mixed`, `bankrupt`, `delisted_other`, `transferred`
- `delisting_return_status`: `measured`, `missing`, `not_applicable`
- `action_kind`: `split`, `cash_dividend`, `stock_dividend`, `spinoff`, `merger`, `share_class_split`, `succession_1to1`, `name_change`
- `date_basis`: `effective`, `observed`
- `close_kind`: `trade`, `quote_midpoint`
- `basis`: `as_traded`, `split_adjusted`, `total_return`, `vendor_return`
- `membership_start_normalization`: `membership_window`
- `membership_end_normalization`: `terminal_entitlement`, `terminal_unposted`

`succession_1to1` records a holding-company reorganization or a re-domicile in which each share
became one share of the successor. Under the convention this contract takes from CRSP, the
security continues and keeps its `security_id`.

## Rules

`tools/qe-secmaster-check.py` reports a finding for each rule below that fails. Input that does
not parse is a different outcome: an unknown column, a bad date, a duplicate `security_id`, or
an id that no row in `securities.csv` defines. Such input stops the run with exit status 2.

| rule | what it checks |
|---|---|
| `sealed` | The snapshot directory was not written twice. Its `manifest.json` equals the pinned manifest byte for byte, and the directory holds no file the manifest does not list |
| `file_hashes` | Every file in the manifest exists with the listed sha256, byte count and row count |
| `as_traded_only` | Rule 1. Every `bars` file has basis `as_traded`. Adjusted and total-return series are functions of the bars, the actions and `as_of`, so they are never stored as facts |
| `identifier_unique` | Rule 2. On any day, a (`kind`, `namespace`, `venue`, `value`) names at most one security. Issuer kinds are exempt. Tickers compare after `-`, `/` and space map to `.` |
| `listing_end_explained` | Rule 3. A listing with a `last_session` has an `end_kind` and one of two things. It has a measured `delisting_return`, or it has a status of `missing` or `not_applicable` with a reason. Only `transferred` is `not_applicable`. An open listing has none of these fields |
| `membership_listed` | Each membership period lies inside a listing of the security. Listings no more than 7 calendar days apart count as one period, which covers a transfer over a weekend and a holiday. In `/2`, a `terminal_entitlement` row may run past its listing's `last_session` to that listing's `delisting_posted_session`, and no further |
| `action_in_listing` | Each corporate action falls inside a listing of the security. There is one exception. A `merger` recorded on the acquired side may fall up to 7 days after an `acquired_*` listing end, because it takes effect on the next session |
| `terminal_dates` | `/2` only. A listing that ended other than by a transfer, with a measured return, has both terminal dates, in the order `last_session` ≤ valuation ≤ posting ≤ `as_of`. A `missing` return has no posting. An open or transferred listing has neither date. One posting ends at most one listing of its security |
| `membership_normalized` | `/2` only. No row starts before `membership_window_start`, and a `membership_window` row starts exactly there from an earlier source start. A `terminal_entitlement` row ends on the posting of exactly one terminal listing of the security, and that listing's `last_session` falls inside the row. A `terminal_unposted` row ends on the `last_session` of exactly one terminal listing with a `missing` return, from a source end 1–7 days later, with no other listing of the security starting in between. Normalizing only clips. A bound that was not normalized has no source value |

The validator does not check that bars stored as `as_traded` really are as-traded. T113.8 checks
the bars against the vendor's own factors.

## Versions

`/1` is the contract T113.5 wrote. `/2` adds the columns and the manifest field marked `/2`
above, and the two rules marked `/2 only`. Every `/1` column, rule and outcome group is unchanged. The validator
reads both. Each table header must be the one its manifest's version names. A `/2` header under
a `/1` manifest stops the run, and so does the reverse. A reader that knows only `/1` refuses a
`/2` manifest by name. It never reads a `/2` table as a `/1` one.

`/2` records three dates for a delisting, because they answer three different questions:

| date | column | it answers |
|---|---|---|
| last tradable session | `last_session` | the last day an order could fill. Tradability ends here |
| terminal valuation session | `delisting_valuation_session` | the day the terminal value refers to |
| return posting session | `delisting_posted_session` | the day the source records the delisting return. A total-return chain applies the return on this day, once |

The posting session gives the security no bar and no tradable day. `tradable_on` in the validator
intersects membership with the raw listing windows only. Neither the 7-day transfer merge nor a
posting makes a day tradable. The posting is also not the time the value became known, so a
predictive feature must not use it as `available_at`.

Each normalization clips a bound. The source value stays beside it, and each clipped row also
goes in the reconciliation report. None of them is a calendar tolerance:

| value | ruling | the bound becomes |
|---|---|---|
| `membership_window` | owner, 2026-12-04 | `membership_window_start`. For the CRSP S&P 500 snapshot this is 1998-04-08. Every membership that starts before its security's first listed session is listed by then. A row that ends before the window is left out of the snapshot |
| `terminal_entitlement` | owner, 2026-12-03 | the delisting-return posting of the one terminal listing. A row the ruling did not normalize gets no extra days |
| `terminal_unposted` | 2026-12-04, delegated by the owner | the last session of a terminal listing whose return is missing, so there is no posting to clip to. Bounded by the same 7 days the transfer merge uses. The missing return stays on the listing, so the outcome groups still count it |

Without a window, a membership that starts before any listing of its security stays a
`membership_listed` finding. So does an end with no posting and no qualifying missing return.

## Outcome groups

The owner's coverage thresholds count errors separately in each outcome group. The contract does
not store groups. `outcome_group` in the validator derives them from the snapshot.

Take a member of an index on a reference date, such as `sp500` on 2008-06-30. The first matching
line gives its group as of the snapshot's `as_of`:

1. Its final listing ended on or before `as_of` other than by a transfer. The `end_kind` gives
   the group. `acquired_cash` is `cash_acquisition`. `acquired_stock` and `acquired_mixed` are
   `stock_merger`, because a stock leg ties the delisting value to another security's price.
   `bankrupt` is `bankruptcy`. `delisted_other` is `other_delisting`.
2. Its ticker on `as_of` differs from its ticker on the reference date: `rename`.
3. It is a member of the index on `as_of`: `still_in_index`.
4. Otherwise: `left_index_still_listed`.

Print the groups with `--groups sp500:2008-06-30 sp500:2014-06-30`. Each group reports its
members, how many of them were delisted, and how many delisted members have a `missing`
delisting return. A measured return of zero does not count as missing.

## Source mappings

Each file in `tools/secmaster_mappings/` maps one source into the contract. It names the source
tables and their columns, says how each contract column is filled, and lists what the source
cannot fill. A test checks that every column a mapping names exists on both sides. The test also
checks that each table the source provides has every contract column mapped or explained.

| file | source | role |
|---|---|---|
| `crsp_ciz.json` | CRSP CIZ format: `stksecurityinfohdr`, `stksecurityinfohist`, `stkdelists`, `stkdistributions`, `stkdlysecuritydata`, `dsp500list_v2` | primary |
| `crsp_siz.json` | CRSP legacy SIZ format: `dsfhdr`, `stocknames`, `dsedelist`, `dsf`, `dsp500list` | cross-check of the CIZ snapshot |
| `wikipedia_sp500.json` | `data/universe/sp500_pit_membership.json`, built from Wikipedia revisions | cross-check of S&P 500 membership |

The CRSP column names come from a read-access probe of the tables. The CIZ mapping's code
tables (exchanges, delistings, distributions, price flags) were then written and checked
against rows read for the coverage measurement (T113.6). The SIZ mapping has not been checked
against any row yet, so its value rules are unverified. A code that is not in its table stops
the build rather than taking a default.

In both CRSP mappings, one PERMNO is one security. The builder gives each PERMNO a `security_id`
from a registry kept across snapshots. The PERMNO itself becomes an identifier with namespace
`crsp.permno`, and the PERMCO becomes a `vendor_issuer_id` with namespace `crsp.permco`.
