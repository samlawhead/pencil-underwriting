# Writes that need particular care

The package upload sequence is `prepare_package_upload` → host PUTs PDF/page PNGs to the returned temporary URLs → `finalize_package_upload` → `get_package`. Registration creates a new version; inspect existing state before retrying an uncertain outcome. The finalizer reports page-image counts and staleness. Verify all images and the rendered snapshot before claiming success. Posting may fulfil an open build request and notify its configured driver; it is not client release.

| Operation | Preserve this behavior |
| --- | --- |
| `update_assumption` | Use a returned editable node ID. `year` is one-based. Omitting it on an annual node writes every modeled year, including the forward year, flattening the existing schedule. A Year 2 edit needs `year: 2`. Pass an array of updates to apply them in one request with one before/after pair; a rejected entry aborts the batch and nothing is saved. |
| Amount units | Standard operating expense nodes generally use dollars/unit/year; commercial ones use dollars/SF/year, or dollars/kW/year for data centers. Standard other-income inputs can be dollars/unit/month. Check the actual node's unit before converting a property total. |
| `update_tax_record` vs `update_property_tax` | The former stores assessor facts; the latter changes modeled tax/abatement configuration. Do not report one as a change to the other. |
| `add_unit_type` vs `update_unit_type` vs `reset_unit_types` | `add_unit_type` creates types (use `types[]` for a whole mix in one recompute) on a deal with no roll; `update_unit_type` patches existing ids; `reset_unit_types` replaces the whole mix with the set seeded from the ACTIVE rent roll, the move after a corrected re-import, since a re-import does not reset types by itself. Reset discards hand-set rents, designations and reno economics on the old types. |
| `update_property_tax` on a development deal | `assessed_basis: "stabilized_value"` with `changed_property_ratio`; `purchase_price` would assess the land. |
| `update_valuation_record` | Stores the user's judgment bands, not a recalculated appraisal. Dollar bands must satisfy strong <= target <= reach. Null clears a field. |
| `update_package_spec` | Edits the book's composition, not the model. Send `changes` (sections on/off, `max` 1-12 for rent comps, full `order`, per-section `notes`, `cover_image`) with `expected_updated_at` from the last read; unknown or off-route section ids are refused and a stale write returns 409 with the current spec. Never use it to record a build; a build is a posted package. |
| `reply_package_comment` / `mark_comment_addressed` | A reply is ONE line saying what changed, sent only after the new version is posted; an agent's reply moves the root comment to `addressed`. An agent never resolves or reopens a comment (403); a person does that in the Design tab. |
| `request_package_build` | Records a rebuild request and pokes the driver, like the Rebuild button. One open request per deal and kind. Use only when a person asks for a rebuild; a build you perform yourself is recorded by posting the package, which also fulfils the open request. |
| `update_loan` | Rates, LTV and fees use decimals. Choose amount OR LTV. Use the intended slot. `interest_only: true` means full-term IO; a partial IO period uses its supported month field. Read the loan back. |
| Commercial leases | Use the existing `entry_id` when available, not a guessed suite match. Null can clear fields. Add/update/delete and approval of proposed imports are separate actions. |
| Commercial configuration | Preserve analysis start date, existing MLA profile IDs and valuation mode. Recoveries offset eligible expenses and must not be double-counted in commercial NOI allocation. |
| Renovations and capital | Generated renovation phases can replace the prior generated schedule; other-capital schedule writes can replace the entire schedule. Inspect the existing schedule and intended scope. |
| Development budget | `budget` replaces all lines; `budget_upsert` merges by existing line ID. Use upsert for an isolated cost change. |
| Waterfall | Replacing class, fee or tier arrays can remove existing economics. Read the whole configuration and include only an intentional complete replacement. |

Use the live descriptions and input schemas for required nested fields. Never submit a guessed deep key merely because a schema has a flexible object. If a batch is not atomic, retain each operation's outcome and re-read partial state before any targeted retry.

## Comp, photo and reusable page workflow

Use `file_comp_selection` for an ordered rent/sale proposal, `get_comp_selection` to read the principal answer and `get_deal_comps` for the Comps tab's current sets. Proposed sets are not approved. Include `source`, `as_of` and `unit_mix`; `update_comp_plans` preserves an existing answer. These tools do not email anyone. Comp `sf` means average area per UNIT for both rent and sale, not total building area. Map it directly to a renderer’s `avg_unit_sf`; never divide this value by units. If the source supplies only building area, calculate its documented total/units before filing or leave null.

Use `list_package_assets`, `prepare_package_asset_upload`, `finalize_package_asset_upload` and `update_package_asset` for the workspace's reusable rendered PNG/JPEG/WebP pages. Preserve source files, approval and hashes separately. Deactivate the superseded version after verifying the replacement's downloaded bytes. Never delete the old version to replace it.

Use `prepare_deal_image_upload`, PUT the image bytes, then `finalize_deal_image_upload` with the returned image id and metadata. Finalization checks the file signature/size and returns its actual SHA256. Re-read `list_deal_images`; edit captions, category and order through `update_deal_image`. Set the cover image id through `update_package_spec`. The existing Photos bucket is public; upload only authorized photo imagery. Signed upload/read URLs are temporary capabilities and belong only in private working files.
