# What building the CLI found in the API

This is a request from the command-line client to whoever is working on
the Rails application (`test.streamingchasers.com`). It is meant to be
read on its own. **It has been answered**: see
[rails-handoff-response.md](rails-handoff-response.md). Everything below
was addressed on the application's `mdc` branch (commits `b871f06`,
`8c14ccf`, `f496920`), and the CLI and its fake were changed to match on
5 October 2026:

| # | Asked for | The CLI now |
|---|---|---|
| 1 | Credits and sales by external id | `works create/update --writer EXT[:SHARE[:DESIGNATION]]`, `--publisher`; credits round-trip by id through `--data`; `sales create --work EXT` |
| 2 | The four missing controllers | `registration-types`, `streamers`, `production-companies`, `tis-territory-types` read the new fields |
| 3 | Catalogs normalized | The wrapper, the bare `errors` list and the missing pagination are no longer special-cased |
| 4 | Spec vs. code | `errors` read as a map of attribute to messages; `works_file_formats` as an envelope; agreement filters sent as `q[...]` |
| 5 | PRO by abbreviation | `--pro ASCAP` goes straight into the path; the lookup request is gone |
| 6 | CWR destinations | `streamingchasers cwr destinations list` |
| 7 | `auth_token` scoping, `mark_sent=0` | `account token` says when it needs `--admin`; `batches csv --no-mark-sent` |
| + | The version handshake (new, from [rails-to-cli-instructions.md](rails-to-cli-instructions.md)) | Sends `X-Client-API-Version`, reads `X-API-Version-Status`; `version` shows both; errors against an older server say so |
| + | A claims paid report (API 1.6.0). It is collection-level, `broadcast_delivery_batches/paid_report`, rather than per batch, because a placement claimed on two sheets is one row; agreed, and no per-batch route is wanted | `batches paid-report [--pro X] [--sheet ID]`; `--sheet` filters the rows client-side |
| + | The recovered royalties on the paid report (8 December 2026), which reached the view without a spec change; [section 9](#9-since-api-170-noticed-8-december-2026) asks for the spec note and bump | `batches paid-report` shows the total recovered, a RECOVERED column per sheet and per placement, and `undated` where the paying statement has no upload time yet |
| + | The full-ingest and statement-coverage fields of 2 to 5 November 2026, and the retired CWR destinations of 20 November, which reached the API views without a spec change; [section 8](#8-since-api-160-asked-6-november-2026-answered-20-november-2026-in-api-170) asked for the rest, answered in API 1.7.0 (`f10bce0`) | `royalty-records` shows NET and CATEGORY (flow-through marked) and filters with `--category`, `--flow-through`, `--ledger-only`, `--owner-account`, `--period`; `royalty-statements list` shows the declared and loaded totals and whether they reconcile; `royalty-statements coverage [--missing]`; `royalty-statements create` without `--source` asks `detect`; `cwr destinations` and connections show a retired destination |

The CLI has still **not been run against the application itself**; the
section at the end says what to try first. What follows is the request
as it was made, kept for the record.

Ordered by how much they matter to a CLI user.

## 1. Works cannot name their writers and publishers (blocking)

`work_params` permits `works_writers_attributes: [:writer_id, ...]` and
`works_publishers_attributes: [:publisher_id, ...]`, and those are
**database IDs** (`WorksWriter belongs_to :writer`). Nothing in the API
ever exposes a writer's or publisher's database ID: the views serve
`id: writer.external_id`. So a client working to the API's own rule
("addressed by `external_id`, never database ids") cannot create a work
with its credits, and `works show` returns credits as `writer_id:
external_id`, which cannot be sent back.

Asked for: accept `writer_external_id` / `publisher_external_id` in the
nested attributes (or resolve `writer_id` as the external ID, since the
spec says that is what IDs are in this API). Until then the CLI's `works
create` and `import` can carry titles, codes and alt titles only, and
documents that the credits go in with `--set` by whatever the server
takes.

The same applies to **sales**: `sale_params` permits `work_id`, a
database ID. The CLI's `sales create --work-id` passes it through and says
so in its help; it should take the work's external ID.

## 2. Four reference controllers are missing

The spec and `config/routes.rb` list `registration_types`, `streamers`,
`production_companies` and `tis_territory_types` under `/api/v1`, but
there is no `app/controllers/api/v1/*_controller.rb` and no view for any
of them (only `admin/` and `my/` versions). A request will raise
`ActionController::RoutingError` / uninitialized constant. The OpenAPI
coverage test checks routes against the spec, not controllers against
routes, so it does not catch this.

`registration_types` matters most: it is how a client finds the
registration type to add a work code under (`works update --code
TYPE_ID:CODE`), and it needs `pro_id` in the response so the type for a
PRO can be found without hard-coding. The CLI's commands for all four are
written against `{ "<segment>": [...] }` with `id`, `name` (`code` /
`description` where the `my/` views have them), and the fake serves
`registration_types` with `id, name, pro_id, description,
work_id_description`.

## 3. Catalogs are the odd one out

`Api::V1::CatalogsController` differs from every other company resource:

- no `authorize_view!` / `authorize_edit!` (a viewer can create and
  delete catalogs; `CompanyScoped` is reimplemented inline);
- the index has no `add_pagination` and no `pagination` block;
- `show` wraps the record as `{"catalog": {...}}` where every other show
  is the bare record;
- validation failures render `{"errors": [...]}` without the
  `"message": "Validation failed"` envelope.

The CLI copes with all four, but they are the kind of drift the spec
cannot express. Suggest making it a normal `CompanyScoped` controller.

## 4. Things the spec says that the code does not

- **`ValidationErrors` schema** says `errors` is an object mapping each
  field to its messages. The view (`api/shared/validation_errors`) emits
  `@record.errors.full_messages`, a flat array. The CLI reads both.
- **`Pagination` is absent** from `catalogs`, `cwr_connections`,
  `royalty_sources`, `sales_file_formats`, `payment_periods`,
  `missing_work_ids` and `candidates`, and `works_file_formats` is a bare
  JSON array rather than `{"works_file_formats": [...]}`. All are listed
  as `OK` responses, so none of this is wrong by the spec, but a client
  has to special-case each. Wrapping `works_file_formats` like the rest
  would be a one-line change.
- `subpublishing_agreements` / `admin_agreements` `index` take
  `assignor_external_id` / `assignee_external_id` as **top-level** query
  parameters, not `q[...]`, unlike the other filtered indexes.
- `sales` `index` documents three `q[...]` filters; the controller takes
  six (`registration_code`, `film_or_series_title`, `episode_title` too).
  The CLI exposes all six.

## 5. The claims endpoints take only a numeric `pro_id`

`Pro.find(params[:pro_id])` in `broadcast_payment_periods`,
`unpaid_broadcasts`, `broadcast_delivery_batches`, `series_chase_scores`
and `rolled_up_productions`, while `/api/v1/pros/:id` uses
`FlexibleFinder` and takes an abbreviation. The CLI resolves `--pro
ASCAP` with one extra request to `/pros/ASCAP`; using `find_pro` in the
nested controllers would make that unnecessary and let
`.../pros/ASCAP/unpaid_broadcasts` work for curl users too.

## 6. No way to list CWR destinations

`company_cwr_connection` create needs `cwr_destination_id`, and
`cwr_destinations` are admin-only (`Admin::CwrDestinationsController`).
A client cannot discover the ID. Asked for: a read-only
`GET /api/v1/cwr_destinations` (id, name, PRO), like the other reference
lists. The CLI's `cwr connections create --destination` says "the web site
lists them" for now.

## 7. Small things

- **Users**: `PATCH /api/v1/users/me` and `reset_auth_token` serve
  `auth_token` in every `me` response, including plain `GET /users/me`.
  Fine for the CLI (it is how `account token` works), but note it is
  served to any `catalog`-scoped OAuth token, which otherwise could not
  write. Consider serving it only on `reset_auth_token`.
- **Works index** `q[title]` searches alt titles too (good); `q` as a
  plain string also works. The spec should drop the plain `q` or keep
  it; the CLI uses `q[title]`.
- **`sales/paid`** and **`paid/pro/:pro_id`** are the only list-shaped
  endpoints that are CSV only; the CLI sends `Accept: */*` for them.
- **`series_chase_scores/recompute`** is nested under a PRO but
  recomputes every PRO. Harmless; the CLI says so in its help.
- **Batch CSV marks the batch sent** on download, including a download
  that fails half way on the client. The CLI warns in its help; a
  `?mark_sent=0` or a separate `POST .../mark_sent` would let a client
  download, check, then mark.
- `royalty_statements` has no `destroy`; the spec agrees. Noted in case
  that is not intentional.

## 8. Since API 1.6.0 (asked 6 November 2026, answered 20 November 2026 in API 1.7.0)

**Answered**, every item, in `f10bce0` "API 1.7.0: coverage endpoint,
statement totals, record filters", and the CLI followed the same day:
`royalty-statements coverage`, the totals in `royalty-statements list`,
the five record filters, the spec and the bump, and `detect` behind
`royalty-statements create` without `--source`. One thing noticed in
following: `q[owner_account]` filters raw royalty records but no view
serves `owner_account`, so a user can filter on an account they cannot
see on a line; `owner_name` is served. Showing `owner_account` in the
record show, at least, would close that. What follows is the request as
it was made.

The full royalty ingest (`docs/royalty-full-ingest-plan.md`) and statement
coverage (`docs/statement-coverage-plan.md`) changed what the API serves
without touching `docs/openapi.yaml`, so the version test did not fire
and the API is still 1.6.0. The CLI followed the jbuilder views on 6
November 2026: `raw_royalty_records` index now carries `net_amount`,
`gross_amount`, `record_category` and `flow_through`, show the deductions,
tax, distribution period and interested-party fields as well;
`royalty_statements` show carries `declared_total`, `loaded_total` and
`reconciled`; the `streamers` breakdown sums `net_amount`. Asked for, in
order of use to a CLI user:

- **Say so in the spec, and bump.** The `OK` responses say nothing of
  the fields, so a view can change under a client with no version
  moving. Describe the record and statement shapes (or at least note
  the net/gross change and the categories in the description) and bump
  `info.version` to 1.7.0, so a 1.6.0 client is told it is outdated.
- **Statement coverage over the API.** The plan's "MCP/API endpoint
  exposing the same join" is done for MCP (`statement_coverage`) and the
  web (`/my/companies/:id/statement_coverage`), not the API. Asked for:
  `GET /api/v1/companies/:id/statement_coverage` serving what the MCP
  tool serves (`expectations`, each with `royalty_source`, `pro`,
  `owner_account`, `owner_label`, `cadence`, `expected_months`,
  `first_expected_period`, `lag_days`, `active`, `missing_periods`,
  `covered_periods`, and the `note` when none are declared). The CLI
  will add `royalty-statements coverage [--missing]` against it.
- **Totals in the statements index.** `declared_total`, `loaded_total`
  and `reconciled` are in show only; in the index they would let
  `royalty-statements list` show which statements did not reconcile
  without a request per statement.
- **Filters for the new axes.** `RawRoyaltyRecord.search_filtered` has
  no `q[record_category]`, `q[flow_through]`, `q[ledger_only]`,
  `q[owner_account]` or distribution-period filter; the CLI would expose
  each as a flag. Until then the category and flow-through are shown but
  cannot be filtered on.
- **Retired CWR destinations (20 November 2026), followed.** The CLI
  shows `active` on `cwr_destinations` and on a connection's
  `destination`, marks the connections of a retired destination, and
  passes the 409 through with its message; its fake has a retired GEMA
  destination. Asked for: the spec to say that `download_acks`,
  `bulk_tickets` (both actions), `cwr_files` `candidates`, `create` and
  `send_to_pro` answer 409 on a retired destination, and that
  `cwr_connections` `create`/`update` answer 422 when pointed at one.
  Another view change under 1.6.0: the bump is overdue.
- **`detect` for statements**: `POST /my/.../royalty_statements/detect`
  (the sniffer behind the bulk dropzone) would let `royalty-statements
  create` go without `--source` when the file says which PRO it is from.
  Only if cheap.

## 9. Since API 1.7.0 (noticed 8 December 2026)

`b06a3db` "Track recovered royalties from sent claims sheets" and
`a63ab2b` "Date paid placements by statement upload, not usage date"
changed the paid report view (`broadcast_delivery_batches/paid_report`)
without touching `docs/openapi.yaml`, so the version test did not fire
and the API is still 1.7.0, the third time a view has moved under the
version. The CLI followed the jbuilder the same day: `recovered_totals`
at the top, `recovered_amounts` and `recovered_lines_count` on each
sheet and placement, `paid_statement_at` on each placement, and
`paid_after_claim` now meaning the paying statement was uploaded after
the sheet went out. Asked for:

- **Say so in the spec, and bump.** Note the recovered fields in the
  `getClaimsPaidReport` description (a sentence on what counts as
  recovered is enough) and bump `info.version`, so that a 1.7.0 client
  learns the report grew. A note in the spec that `paid_after_claim`
  compares the statement's upload time, not the usage date, would spare
  the next reader the surprise in `a63ab2b`.
- **Serve money as the API serves money.** The recovered amounts are
  floats (`round(2).to_f`), where every other amount in the API,
  `net_amount` and `declared_total` among them, is a decimal string.
  30.10 arrives as `30.1`; the CLI formats it back to the cent, but a
  client summing JPY and GBP alike has to know. Strings would match.

## What to try first against the application

The shapes that changed in answer to this note come first: credits and
sales by external id, the four new reference lists, catalogs, and the
validation-error map.

```console
$ streamingchasers version --host localhost:3000               # if the server is older than this program, stop: it is not deployed yet
$ streamingchasers auth login --host localhost:3000            # the OAuth flow end to end
$ streamingchasers companies list && streamingchasers companies use <name>
$ streamingchasers works list --title <word> ; writers list ; publishers list ; catalogs list
$ streamingchasers works-file-formats list ; registration-types list ; cwr destinations list
$ streamingchasers works create --id CLI-1 --title "CLI test" --writer <ext>:100 --publisher <ext> --code <type>:<code>
$ streamingchasers works get CLI-1 -o json | streamingchasers works update CLI-1 --data -   # credits round-trip
$ streamingchasers sales create --work CLI-1 --film-title "CLI test film"
$ streamingchasers writers create --id CLI-1                    # the validation-error map
$ streamingchasers works-uploads create --file <csv> --format <id> --wait ; works-uploads report <id>
$ streamingchasers royalty-statements create --file <csv> --source <name> --wait ; royalty-statements streamers <id>
$ streamingchasers chase list --pro ASCAP ; unpaid list --pro ASCAP ; periods list --pro ASCAP
$ streamingchasers batches preview --pro ASCAP --period <id>       # do not create against real data
$ streamingchasers cwr connections list ; cwr tickets candidates --connection <id>
```

Where the application and the fake (`internal/fakeserver`) disagree, the
fake is wrong: fix it there, and the CLI test that then fails says what
the CLI must change.
