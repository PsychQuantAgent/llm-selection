# data/

## model_cards.csv

The plugins under `plugins/` link to this file, so an installed plugin carries a copy of it. Consumers match rows by `model_id`; add columns at the end.

One row per model id: what the vendor documents about it, with the page it came from and the date it was read.
The first slice covers the current lineup of OpenAI (GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna) and Anthropic (Claude Fable 5.2, Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5). Gemini and local models are not in yet.

### Rules

- **Vendor documentation only.** A cell comes from the vendor's own page, named in `source_urls`. A third party's number does not go in this file; benchmark results are a different kind of data.
- **Empty means not read or not documented.** It never means zero and never a guess. `notes` says what was not read.
- **Computed values are marked.** A value the page does not print but follows from what it prints (for example a multiplier from two printed prices) is named in `notes` after the word `computed:`, with how. A value the page prints is not marked.
- **Every row carries `checked_on`.** When a vendor page changes, change the row and the date together; git keeps the earlier version.
- **Prices are USD per 1M tokens, Standard processing, short context**, unless the column says otherwise.
- **Public repository.** Only facts the vendors publish. No keys, no accounts, no text from any source being studied.
- Lists inside a cell are separated by `;`.

### Columns

| column | meaning |
|---|---|
| `vendor`, `model_id` | the id to call; `model_id` is unique |
| `display_name`, `vendor_positioning` | the vendor's name and its own one-line description |
| `vendor_strength_rank` | the order the vendor's model-selection guide gives, 1 = strongest fit; empty when the vendor gives none |
| `reasoning_mode` | how thinking is controlled: `reasoning` (OpenAI effort parameter) or `adaptive` (Anthropic adaptive thinking; whether it can be switched off is in `notes`) |
| `effort_levels`, `default_effort` | only when the model page lists them |
| `context_tokens`, `max_input_tokens`, `max_output_tokens` | limits as documented |
| `knowledge_cutoff` | the vendor's stated cutoff (Anthropic: the reliable-knowledge cutoff) |
| `input_modalities`, `output_modalities` | as documented |
| `price_in_usd_per_mtok`, `price_out_usd_per_mtok`, `price_cached_in_usd_per_mtok` | Standard, short context |
| `price_batch_in_usd_per_mtok`, `price_batch_out_usd_per_mtok` | Batch |
| `long_context_threshold_tokens`, `long_context_in_multiplier`, `long_context_out_multiplier` | above the threshold the whole request is billed at these multiples; empty when the vendor documents no long-context premium (the row's `notes` says so) |
| `speed_and_discount_modes` | multiples and discounts for fast, flex, batch, background and similar modes |
| `special_endpoints` | endpoints that only some models have and that change the price or the use |
| `retirement_not_before` | the vendor's retirement commitment |
| `source_urls`, `checked_on` | where and when |
| `notes` | what was not read, how a value was computed, anything that changes how to read a row |

### Not here yet

Quality on any task. That is a benchmark result, measured on our own tasks, and belongs in a separate file with the conditions needed to reproduce it (issue #1).
