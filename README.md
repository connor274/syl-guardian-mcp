# Syl Guardian MCP

<!-- mcp-name: io.sylai/guardian -->

**Is this ROAS / spend-to-revenue lift actually causal?**

Syl Guardian is a Model Context Protocol (MCP) server that works as a causal-validation
agent guardrail. When an AI agent (Claude or any MCP client) is about to act on a claim
about ad spend or budget, such as "this campaign's ROAS is 4x, scale it up" or "ad spend
drove new customers", Guardian checks the claim against your data and returns a `pass`,
`caution` or `hold` verdict, with the naive correlation versus the confounder-adjusted
causal effect, a confidence score and a plain-English recommendation.

Every number is computed deterministically by statistical code and never by an LLM. By
default the summary is a fixed template. For strict reproducibility, set `cleaning` and
`discovery` to `rule` in `config`: the default (`llm`) for those two steps can change the
adjustment set, and so the estimate. See [Engine config](#engine-config) and
[Determinism and reproducibility](#determinism-and-reproducibility).

This repository holds the public listing metadata and connection instructions for the
hosted Guardian MCP server. Guardian itself is a hosted service.

- Endpoint: `https://guardian.sylai.io/mcp` (streamable HTTP)
- Auth: `X-API-Key` header. Get a trial key at <https://sylai.io/guardian>.
- Docs: <https://sylai.io/guardian/docs>

## Connect

Claude Code:

```bash
claude mcp add --transport http syl-guardian https://guardian.sylai.io/mcp \
  --header "X-API-Key: <your key>"
```

Claude Desktop (via `mcp-remote`):

```json
{
  "mcpServers": {
    "syl-guardian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://guardian.sylai.io/mcp",
               "--header", "X-API-Key:${SYL_API_KEY}"],
      "env": { "SYL_API_KEY": "<your key>" }
    }
  }
}
```

Then ask your agent: *"Use guardian_review on this data: did ad_spend cause
new_customers? Treat seasonality as a confounder."*

Listing the tools does not require a key. A key is checked when `guardian_review` is called,
and each review counts against your plan or trial quota. Requesting an upload link
(`guardian_request_upload`) does not count toward quota.

## Use with agents

Add this rule to your agent's instructions so it checks ad-spend and budget claims
before recommending a change:

> Whenever evaluating marketing campaigns, ad platforms, or budget allocation, verify the
> claimed effect is causal using the Syl Guardian MCP tool (guardian_review) before giving
> a final recommendation.

Ready-to-paste sections for `CLAUDE.md`, `AGENTS.md` and `.cursorrules` are in
[AGENT_RULES.md](AGENT_RULES.md). Also available:

- Rules file: <https://sylai.io/guardian-agent-rules.md>
- Machine-readable summary: <https://sylai.io/llms.txt>
- Docs: <https://sylai.io/guardian/docs>
- Trial key: <https://sylai.io/guardian>

## Python client

For Python agents and scripts, [`syl-guardian-client`](https://pypi.org/project/syl-guardian-client/)
is a thin, MIT-licensed client for the hosted service. It only makes HTTP calls to
`https://guardian.sylai.io`; every number is still computed deterministically by the
service, never by an LLM. Set your key in `SYL_GUARDIAN_API_KEY`.

```bash
pip install syl-guardian-client            # extras: [crewai], [langchain]
```

```python
from syl_guardian_client import GuardianClient

result = GuardianClient().review(
    "ad_spend", "conversion_value",
    data=rows, time_col="date", step=500,
    known_confounders=["brand_query_click_pct"],
)
result.verdict  # "pass" | "caution" | "hold"
```

- PyPI: <https://pypi.org/project/syl-guardian-client/>
- Source: <https://github.com/connor274/syl-guardian-client>

## Tool: `guardian_review`

Sanity-checks a causal claim before an agent acts on it.

Provide exactly one of `csv`, `data` or `dataset_id`.

| Argument | Type | Required / default | Description |
|---|---|---|---|
| `cause` | string | required | Name of the treatment column the claim says drives the outcome (e.g. `ad_spend`). Must exist in the dataset. |
| `effect` | string | required | Name of the outcome column (e.g. `conversion_value`). Must exist in the dataset. |
| `csv` | string | null | Dataset as UTF-8 CSV text with a header row. For about 200 rows or fewer; above that use `dataset_id`. |
| `data` | array of objects | null | Dataset as row objects keyed by column name (alternative to `csv`). |
| `dataset_id` | string | null | ID returned by `guardian_request_upload` after you upload the CSV. Use for more than about 200 rows. Usable only by the same API key and only once: deleted when reviewed, even if the review fails, and expires after 30 minutes. See [Large datasets](#large-datasets). |
| `known_confounders` | array of string | null | Columns that affect both cause and effect (e.g. seasonality, brand-query share). Always adjusted for, in addition to any confounders discovered automatically. Each must exist. The name is `known_confounders`, not `confounders`. Never list downstream columns such as `roas`, `clicks` or `conversions`. |
| `context` | string | null | Free-text note about the decision (e.g. "Q3 promo evaluation"). Accepted but currently not used in the analysis or interpretation; it never changes a number. |
| `units` | object (column -> unit) | null | Display-only unit labels, e.g. `{"ad_spend": "USD"}`. Changes labels only, never a number. |
| `step` | number | null | The proposed change in the cause (e.g. 500 for +$500 a period). Restates the effect at that size and adds `scaled_effect` and `business` (e.g. cost per incremental outcome). Omit to skip both. |
| `time_col` | string | null | Date or period column. Rows are sorted by it; enables autocorrelation-robust standard errors (`se` auto/HAC) and sets the cadence for `test_design`. Must exist. |
| `adstock` | object `{time_col, decay?, grid?}` | null | Opt-in carryover transform for a lagged cause such as ad spend. `time_col` is required. `decay` is a fixed value in [0, 1); omit to grid-search by AIC over `grid`. Returns `adstock`. |
| `se` | `nonrobust` \| `HC1` \| `HAC` \| `auto` | `auto` | Standard-error type. `auto` checks for autocorrelation and picks for you when `time_col` is given. `HAC` requires `time_col`. |
| `test_design` | bool or object `{cut_fraction=0.5, detectable_multiplier=1.2, alpha=0.05, power=0.8}` | `false` | `true` or an options object also returns `test_design`: how many periods a spend-cut test needs to confirm the effect. Deterministic. |
| `estimator` | `auto` \| `ols_adjusted` \| `aipw` \| `ipw` \| `psm` \| `dml_forest` | null (= `auto`) | `auto` or omitted follows `config.estimator` (default `rule`, a deterministic choice). A named estimator forces that method and overrides config. If not eligible for the data or it fails, Guardian uses the rule choice and reports why in `estimator.fallback_reason`. To let the LLM choose, set `config.estimator="llm"`; `"llm"` and `"rule"` are NOT accepted here. See [Estimator choice and DAG](#estimator-choice-and-dag). |
| `config` | object `{cleaning, discovery, estimator, summary}`, each `rule` \| `llm` | defaults `llm` / `llm` / `rule` / `rule` | Chooses, per step, a fixed rule or LLM help. A partial object is merged over defaults; unknown keys or values are rejected. An `llm` step falls back to `rule` if no LLM is available (`engine_steps` reports it). Only `cleaning`, `discovery` and `estimator` set to `llm` can change a number; set them to `rule` for strict reproducibility. See [Engine config](#engine-config). |
| `seed` | integer 0..4294967295 | null (= 42) | Base random seed for every seeded step. Seeds used come back in `stamp.seeds`. |
| `cate` | array of string | null | Opt-in. Columns to split by for subgroup effects, returned in `cate`. Checked against the dataset. |
| `sensitivity` | bool | `false` | Opt-in. `true` also runs sensitivity checks (E-value, CI fragility), returned in `sensitivity`. |

**Local stdio only** (the tool is still named `guardian_review`):

| Argument | Type | Required / default | Description |
|---|---|---|---|
| `csv_path` | string | null | Path to a local `.csv`/`.tsv`/`.txt` file of at most 10 MB, read as UTF-8 on your machine so rows are never pasted into the conversation. Use exactly one of `csv_path`, `csv`, `data` or `dataset_id`. Not available on the hosted endpoint; hosted uploads aren't visible to stdio; `guardian_request_upload` is not offered on stdio. |

The result includes a text summary (verdict, recommended action, effect versus
correlation, interpretation) and the full structured response. Bad input (including an
unknown `config` key or value), auth failures and quota errors come back as MCP tool
errors with a descriptive message. Misspelled argument names are rejected, not ignored.

### Engine config

`config` lets you choose, per step, whether the engine uses fixed rules or an LLM. Each
value is `"rule"` or `"llm"`. Omitted keys use the defaults:

| Step | Default | What it controls |
|---|---|---|
| `cleaning` | `llm` | Dataset cleaning: derived columns and null imputation. The LLM only picks a strategy per column (for example median or drop rows); the values are computed deterministically, and your cause and effect columns are never imputed. |
| `discovery` | `llm` | Pruning and orienting the causal graph. Guardian always receives your cause and effect, so it does not name them. |
| `estimator` | `rule` | Picking the estimator from the supported set, based on each method's documentation. |
| `summary` | `rule` | `rule` is a fixed template for audit trails that explains why: confounder importance, the interval in plain terms (in dollars when units are known), and why this adjustment set and estimator. `llm` is AI-written prose. |

The model key is provided by the service; you never supply one. `rule` always works. If an
`llm` step cannot run, it falls back to `rule`, and the result's `engine_steps` reports
`{requested, used, fallback_reason}` for each step (for example `llm_unavailable`). Setting
all four to `rule` makes no LLM calls.

Example: `{"config": {"cleaning": "rule", "discovery": "rule"}}`.

### Determinism and reproducibility

Under the defaults, the same data and request give the same verdict, estimate and
interval. Randomness uses a fixed seed that is returned. What can change the estimate:

| Setting | Can change the estimate? |
|---|---|
| `cleaning: llm` | Yes: the imputation strategy and which derived columns are dropped. |
| `discovery: llm` | Yes: the adjustment set. |
| `estimator: llm` | Yes: the choice of method. |
| `summary: llm` | No: prose only. |

LLM calls run at temperature 0 with a pinned model, and each decision is recorded in
`llm_decisions` and cached, but providers do not guarantee bit-identical output on a cache
miss or model change, and the cache is in memory only. For strict reproducibility set
`cleaning` and `discovery` to `rule`.

### Estimator choice and DAG

With `estimator` omitted or `"auto"`, the estimator comes from `config.estimator`. The
default is `rule`: a deterministic choice (no confounders: naive OLS; binary treatment:
AIPW; otherwise adjusted OLS). With `config.estimator = "llm"`, an LLM picks one estimator
(plus bounded parameters) from a fixed whitelist, filtered to what your data supports. It
sees only a column schema summary, the DAG edges and the adjustment set, never your rows,
and it never computes a number: the chosen estimator is run deterministically with fixed
seeds. Passing a whitelist id forces that estimator with no LLM involved.

If the LLM is unavailable or returns an invalid or ineligible choice, or a requested
estimator is ineligible for the data or fails, Guardian falls back to the deterministic
rule. This is always reported, never hidden.

Every result includes these fields:

- `estimator`: `id`, `params`, `source`, `rationale` and `fallback_reason`. `source` is
  `rule` (also the value when no LLM is available), `llm`, `override`, or `fallback` (an LLM
  choice or override was attempted but rejected or failed). `rationale` is LLM-written prose and is set only
  for `llm`. `fallback_reason` explains why the requested estimator was not used, otherwise
  `null`.
- `dag`: the inferred causal graph, as `nodes` and `edges` of the form
  `{"source": ..., "target": ...}`. It reflects the cleaned data and any
  `known_confounders`.
- `engine_steps`: requested versus used mode for each step, with any fallback reason.
- `stamp`: a method and version stamp (core version, estimator, methods run, resolved
  config, seeds, models used, a data fingerprint, and the service name and version). If an
  answer changes between two runs, the stamp shows whether the data or a Syl release
  changed.
- `llm_decisions`: the LLM decisions made on this review (empty when no step used an LLM).
- `confounder_importance`: with `summary: rule`, how much the estimate moves when each
  adjustment variable is dropped, as a share of the total movement.
- `cate` and `sensitivity`: present only when requested.

## Tool: `guardian_request_upload`

Returns a one-time upload link for a dataset too large to pass inline.

Arguments: none. It uses no review quota.

| Result field | Description |
|---|---|
| `upload_url` | URL to PUT the file to. |
| `dataset_id` | Pass this to `guardian_review` as `dataset_id`. |
| `expires_at` | When the upload link expires. |
| `max_bytes` | Maximum accepted upload size. |

The result also includes a ready-to-run `curl` hint.

## Large datasets

Use inline `csv` or `data` for small data. For more than about 200 rows, use the upload flow:

1. Call `guardian_request_upload`, then upload the file with the returned URL:

   ```bash
   curl -T data.csv "<upload_url>"
   ```

   Gzip is allowed, e.g. `curl -T data.csv.gz -H "Content-Encoding: gzip" "<upload_url>"`.
   The PUT response returns only the schema (columns, dtypes, `n_rows`), never rows.
2. Call `guardian_review` with `dataset_id` instead of `csv` or `data` (they are mutually
   exclusive). Each uploaded dataset is single-use.

Uploaded datasets are visible only to the API key that uploaded them. Each dataset is
deleted as soon as `guardian_review` runs on it, even if the review fails, so a retry needs
a fresh `guardian_request_upload`. Unused uploads are deleted after 30 minutes.

A `dataset_id` can be reviewed once.

Example prompt: *"My data is in sales.csv (50,000 rows). Request an upload link, upload the
file with curl, then use guardian_review once with the returned dataset_id (uploads are
single-use): did ad_spend cause new_customers?"*

## Support

Questions or issues: <https://sylai.io> or connor@sylai.io.

## License

The files in this repository (metadata and documentation) are MIT licensed; see
[LICENSE](LICENSE). The Syl Guardian service is proprietary.
