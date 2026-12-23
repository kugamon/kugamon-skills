# Changelog

All notable changes to this repository are documented here. This project loosely follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [Released]

## [0.7.0] — 2026-12-23

Kugamon Subscription Management (`kuga_sub`) 7.2, released 23 December 2026, and corrections from the Quote to Cash Master Knowledge document as of 16 December 2026.

### Added

- Package versions table — a `kuga_sub` 7.2+ row.
- **Workflow 4** — when a second Activated Contract on an Account is refused, and how several in one save are checked; the "Renewal Order not created" Task left when a renewal order can't be created.
- `references/queries.md` — open "Renewal Order not created" Tasks; Subscriptions cancelled earlier whose Order Service Line was never cancelled; the currency check for Merge Contract in a multi-currency org.
- `references/troubleshooting.md` — a renewal order that wasn't created; "You can only have one Effective Contract per Account."; a Subscription's Service Term shown as a whole number; a Tax Location that can't be changed on a Released Order.
- **Product Setup** — the Service flag can't be changed once the Product is on a Quote, Order or Invoice line.

### Changed

- **Workflow 4a** — from `kuga_sub` 7.2 there is no set number of Subscriptions per cancelling update or transaction. The 200-per-update rule now applies only below it. Upgrading doesn't repair Subscriptions missed earlier.
- **Workflow 4c** — an eligible primary Contract must have the same currency, in a multi-currency org.
- `references/fields.md` — Subscription Quantity holds 4 decimals; Service Term is rounded to the Product's Service Term Scale.
- `references/amounts-and-renew.md` — what Total, Subtotal and Net Amount include on a Quote and Order.
- **Workflow 4** — the renewal jobs are named as they are on the Subscription Automation screen.
- Version `0.6.1` → `0.7.0` in `SKILL.md`, `plugin.json` and `marketplace.json`.

### Fixed

- **Tax** — the Tax Location is locked on a Released Order. The skill had said that it could be changed there and that the tax on the Order's Invoices would follow.

### Notes

- Docs-only change. The other four reference files are unchanged.

## [0.6.1] — 2026-12-15

### Added

Record-level content from the Quote to Cash Master Knowledge document as of 14 December 2026 (sections 3.1.2, 3.1.3 and 3.9.4) that 0.6.0 didn't carry:

- **Additional Account Info** — three new points in `SKILL.md`: when Days Till Payment Due is set from Payment Terms, and that other values and later edits are kept; the credit fields (Credit Limit, Credit Available, Credit Terms, Halt Reason) are for reference only and stop nothing; Account Balance is set by Kugamon from Approved and Released Orders.
- **Stripe refunds** — a new point in Workflow 6: a refund from Kugamon's screens is recorded only when Stripe answers `succeeded`; any other answer shows "Refund request failed." and records nothing although Stripe has accepted the refund; a refund Stripe fails later isn't picked up. The Refunds point adds that a Stripe or manual refund is `Completed` and copies the original's Payment Type.
- `references/fields.md` — an **Additional Account Info** table: every AAD field, what a new AAD takes from Kugamon Settings, which fields are copied to documents and which are for reference only, and the packaged picklist values. The Parent Transaction row adds what a refund copies.
- `references/troubleshooting.md` — four entries: an Account on credit hold still gets Quotes and Orders; "Refund request failed." when Stripe has the refund; a Completed refund the customer never received; an Invoice whose Due Date or Payment Terms differ from the Order's.

### Changed

- The Contents entry for `references/fields.md` lists Additional Account Info.
- Version `0.6.0` → `0.6.1` in `SKILL.md`, `plugin.json` and `marketplace.json`.

### Notes

- Docs-only change. The other seven reference files are unchanged.
- Left out, because the Master Knowledge doesn't settle them: whether Orders created from an Opportunity or Account take the AAD's Carrier, and whether Orders take Billing Method.

## [0.6.0] — 2026-12-14

### Added

Record-level content from the Quote to Cash Master Knowledge document as of 14 December 2026:

- **Tax** — a new section in `SKILL.md` ("How Kugamon is built", after Pricing and Decimal Prices): what decides a line's tax (the line's Tax Location, the Product's Taxable boxes and its VAT/GST); a tax-exempt customer is a blank Tax Location; the Taxable boxes on the AAD, Quote and Order are for reference only; rates are copied when a line is created; changing the header's Tax Location resets every line; Generate Order uses today's rates.
- **Stripe payments** — a new part of Workflow 6: card and bank (ACH) payment statuses, the Payment Type set from the Stripe payment method, the webhook path and the five events to subscribe, what isn't recorded from Stripe, and the Online Payment link's amount rule.
- `references/fields.md` — a **Tax fields** table; the Payment Type values.
- `references/queries.md` — two tax queries: a line's tax inputs, and open Quotes that still carry a Tax Location.
- `references/troubleshooting.md` — a **Tax** group, six Stripe and payment entries, and a Date Closed entry.
- Package versions table — a `kugo2p` 11.0.5+ row for the behaviours below.

### Changed

- **Workflow 1** — Date Closed is set the first time a Quote becomes Won, Lost or Cancelled, by any route; a direct write of Record Status sets it too.
- **Workflow 5** — New Invoice takes its Due Date from the AAD's Days Till Payment Due (not Kugamon Settings'); editing the Invoice Date resets the Due Date the same way.
- **Workflow 6** — `Pending` covers a Stripe bank payment waiting on the bank; `In Process` is explained; only `Reversed` and `Voided` remove a Payment's applications, by design.
- **Common Issues** — "tax flags" corrected to "Tax Location"; two new entries (an exempt customer still charged tax; a Stripe bank payment Pending for days).
- Version `0.5.1` → `0.6.0` in `SKILL.md`, `plugin.json` and `marketplace.json`.

### Notes

- Docs-only change. The other six reference files are unchanged.

## [0.5.1] — 2026-12-05

### Changed

- **The skill is no longer marked beta.** `status: Beta` is removed from the `SKILL.md` frontmatter: the skill is live and in production use. Its guidance is unchanged.
- Version `0.5.0` → `0.5.1` in `SKILL.md`, `plugin.json` and `marketplace.json`, so installed copies pick up the change.

### Notes

- Docs-only change.

## [0.5.0] — 2026-11-26

### Changed

- **The skill is now `SKILL.md` plus nine reference files** in `plugins/kugamon/skills/kugamon-full-qtc-submgmt/references/`. `SKILL.md` keeps the start-here rules and the workflows (923 → 522 lines); the long tables, query lists and full texts are read only when a task needs them:
  - `object-model.md` — every kugo2p object with its label, key prefix and purpose; the kuga_sub object and fields.
  - `fields.md` — field tables for Opportunity, Opportunity Product, Quote and lines, Order and lines, Shipment, Invoice, Payment, Subscription, APD and Quote Chat.
  - `queries.md` — the query library for every workflow.
  - `order-release.md` — the trigger map, what Release builds, size limits.
  - `pricing-and-decimals.md` — price lookup order, Account Pricing, Tiered Pricing, kits, configurable products, header discount, Price Scale and the 6-decimal field matrix.
  - `amounts-and-renew.md` — amount fields, comparison rules and examples; the `kuga_sub__Renew__c` guide.
  - `record-types-and-names.md` — record types; Name formats and sample-data rules.
  - `subscriptions-and-contracts.md` — the full text of Workflows 4a–4d (cancel, merge, refresh). `SKILL.md` keeps a short version of each with the warnings.
  - `troubleshooting.md` — Common Issues in full. `SKILL.md` keeps the six that come up most.
  - Appendices A–E are replaced by these files.
- **Package versions are listed in one place** — the Package versions table under Package Detection. Headings and body text no longer carry "(kugo2p v11.0+)" or "(kuga_sub v7.1+)"; they say "see Package versions". The skill's own `version` stays in the frontmatter. The description now says "merging contracts" without a version.
- "Consistency Checking and Synchronization" is replaced by **Quote and Opportunity Sync** (see Fixed).
- The Contents list includes the reference files, and its note now says where new material goes: rules and steps in `SKILL.md`, long tables and query lists in the matching reference file, versions only in the Package versions table.
- Version `0.4.3` → `0.5.0` in `SKILL.md`, `plugin.json` and `marketplace.json`. README repo layout shows the `references/` folder.

### Added

Record-level content that 0.3.0 dropped, restored from 0.2.7 and checked against the Quote to Cash Master Knowledge document and a live org's schema, plus related record-level behaviour:

- **Workflow 1 (Quote Creation)** — Steps 0–5: the Opportunity and its Products (and when a new Quote copies them); the checks before creating; what Kugamon fills in from the AAD and Kugamon Settings; Expiration Date; Primary; what can't change after creation; adding lines; Record Status, the status links and Sent-by-email; comparing amounts.
- **Workflow 2 (Order Management)** — Generate Order and the other ways to create an Order (one Order per save through the API); contacts and addresses; statuses and their dates; the checks before a status change; changing Record Status through the API; the Primary Order.
- **Workflow 3 (Order Release)** — what Release builds for each Application Settings combination; one transaction; re-releasing; Assets and Refresh Assets; the ~500-line ceiling.
- **Workflows 5–7** written out — Invoices (how they're created, Invoice Schedules, Record Status / Posted / Payment Status, Balance Due), Payments (statuses, how payments are applied, refunds, gateways), Shipments (grouping, numbering, statuses).
- New sections: **Writing Kugamon Records Through the API**, **Additional Account Info (AAD)**, **Pricing and Decimal Prices**.
- Reference material: all 51 kugo2p objects; Account Pricing, Tiered Pricing (Volume and Slab), kits and bundles, configurable products and the header discount; the record type query; tax and VAT/GST, kit, configuration, tier and Account Pricing queries; the longer amount-field tables, examples and ACV troubleshooting; field tables for every main object.
- Quote Chat: the Body Preview format, no notifications, when chat is available or read-only, what deleting a Quote or participant removes.
- Common Issues for sync, Quote expiration, AAD defaults, Sent status, Generate Order, refused status changes, inserting several Orders, the CPU limit, invoices, payments and Quote Chat.

### Fixed

- **Quote → Opportunity sync is one way.** The old rule — "when updating quotes OR opportunity line items, synchronize both sides" — would have the agent edit Opportunity Products that the next sync overwrites or deletes. With sync on and the Quote Primary, change the Quote; only when sync is off (or the Quote isn't Primary) keep both sides in step by hand.
- **Invoice amounts are 2 decimals.** 0.3.0–0.4.3 said the Invoice Line Line, Net, Total, Tax, VAT, Line Discount and Balance Due amounts render 6 decimals. Only the Invoice Line's Sales Price (a formula reading the Order line) and Effective Price carry line prices; amounts and totals stay at 2.
- **Documents show each line at its Product's Price Scale**, not "all 6 decimals". Standard record pages, list views and reports show 6 decimals for every Product.
- **Price Scale is 2 to 6, blank = 2** (was "observed values 4, 5, 6; blank = org default").
- **A price written through the API with more decimals than the Price Scale is stored as written**; Kugamon's screens and documents round it (was: "APD-driven validation enforces the cap").
- **A blank Sales Price through the API gets the List Price only** — Account Pricing and Tiered Pricing apply only in Add Lines and Edit Lines.
- **`OpportunityLineItem.UnitPrice` displays 2 decimals but stores the synced price unrounded** (was: "2-decimal; read the quote line for full precision").
- **Quote Expiration Date** defaults to today + Quote Valid In Days, and to today when that setting is blank (was "default: 30 days").
- **Quote and Order status**: `kugo2p__RecordStatus__c` holds the value and is the field to report on; `kugo2p__Status__c` is the formula with links.
- **APD field names.** `kugo2p__Taxable__c`, `kugo2p__Configurable__c` and `kugo2p__Kit__c` don't exist; the fields are `kugo2p__TaxableSales__c` / `TaxableUsage__c` / `TaxableExcise__c` / `TaxableVAT__c`, `kugo2p__ConfigurationMethod__c` and `kugo2p__KitBundle__c`.
- **Quote and Order lines look up the APD**, not Product2 (`kugo2p__Product__c`, `kugo2p__Service__c`); the APD's `kugo2p__ReferenceProduct__c` is the Product2.
- **`kuga_sub__Track__c` is on Product2 and Order Service Lines only.** The trigger map said it propagates to Opportunity Products and Quote Lines, and the field tables listed it on Order Product Lines.
- **Asset has no `kuga_sub__Renew__c`.** The Asset section now lists kugo2p's own Asset fields, including `kugo2p__OrderProductLine__c`, which is how an Order's Assets are found.
- **Quote Chat fields.** `kugo2p__Type__c` is a formula with three values (`Internal User`, `Portal / Community User`, `Contact`); `kugo2p__ParticipantName__c`, `kugo2p__Email__c` and `kugo2p__Title__c` are formulas. The posting steps no longer tell the agent to write `ParticipantName__c`, and the automated-posting rule now names the service-account User instead. Chat Message is a master-detail child of its participant; the Participant Key is a unique External ID.
- **Record types.** Quote to Cash adds no Quote or Order record types; kuga_sub adds `New`, `Expansion` and `Renewal` (the mapping said Opportunity "New" → Quote "New Business"). Create without `RecordTypeId` when the org has none, and match on `DeveloperName`. The Payment Method, Recurring Charge and Processor Connection lists match the packages.
- **Queries that wouldn't run.** 0.2.7's queries used fields that don't exist, e.g. `kugo2p__DateOrdered__c` (the Order date is `kugo2p__OrderDate__c`), `kugo2p__KugamonInvoice__c` on Invoice Line (it's `kugo2p__Invoice__c`), `kugo2p__DateInvoice__c` / `kugo2p__DateDue__c` (`kugo2p__InvoiceDate__c` / `kugo2p__InvoiceDueDate__c`), `kugo2p__DatePayment__c` (`kugo2p__Date__c`), `kugo2p__PaymentX__c` / `kugo2p__Amount__c` on Applied Payment (`kugo2p__Payment__c` / `kugo2p__AmountApplied__c`), the Tier, Kit/Bundle Member, configuration and tax fields, and `kugo2p__TaxExempt__c` on the AAD. All restored queries use the real names.
- **Name formats.** Shipment is `SHP-{0000000}` (Appendix E listed it as a bare sequence); Subscription is `SUB-{0000000}`.
- **Accounts without an AAD.** Through the API, a Quote or Order for an Account with no AAD creates one; only two or more AADs are refused.

### Notes

- Left out on purpose: the 0.2.7 Apex internals (trigger inventories, trigger-handler behaviour, class logic, batch-job internals) and anything the Master Knowledge document still marks as to be confirmed.
- Every SOQL query in `SKILL.md` and the reference files was run, read-only, against a live org with both packages installed, with placeholders replaced. Kugamon's custom settings (including Application Settings) are protected and can't be queried in a customer's org; the skill says so instead of giving a query.
- Docs-only change.

## [0.4.3] — 2026-11-26

### Changed

- **`SKILL.md` reorganized.** Sections were moved into a reading order; no guidance was added or taken out.
  - A proper title and a deployment-modes table replace the "Kugamon Use Cases" header and its four repeated "Full lifecycle skill for…" lines.
  - New **Contents** list with four groups: Start here → How Kugamon is built → Workflows → Troubleshooting and reference. It ends with a note to keep this order when the skill is extended.
  - **Start here:** Package Detection, the Pipeline Forecasting rule, then Consistency Checking and Synchronization (moved up from near the end).
  - **How Kugamon is built:** Object Model Overview, Order Release Architecture (renamed from "Apex Triggers / Apex Class Logic"), Product Setup, then Decimal Price Precision (moved down from the top so it sits next to Product Setup, where `kugo2p__PriceScale__c` lives).
  - **Workflows** now run in order, 1 through 8. Workflow 8 (2-way Quote Chat) had been placed above the Object Model, before Workflow 1.
  - Common Issues, then Appendices A–E. In Appendix A, "Order Service Line cancel fields" now follows "Order Line kuga_sub Fields".
  - A `---` rule between every top-level section; two "above" / "at top" cross-references now say "below" to match the new order.
- Version `0.4.2` → `0.4.3` in `SKILL.md`, `plugin.json` and `marketplace.json`.

### Fixed

- Removed a sentence in the Order Release architecture section that said the v0.2.x trigger inventory and class-logic descriptions "are preserved". They are not in the file (see Notes).
- `CHANGELOG.md`: the 0.3.0 – 0.1.0 entries are back to their full text; they were shortened when the history was restored after the 0.4.2 release.

### Notes

- **0.3.0 left content out of `SKILL.md`, and its notes did not say so.** The 0.3.0 file was a condensed version of 0.2.7. Missing since then: the kugo2p and kuga_sub Apex trigger inventories; the Apex class logic (KugamonHelper methods, Kontroller, KugamonSyncService, trigger-handler behaviour, batch jobs, settings); the step-by-step Workflow 1 (Steps 0–4 with SOQL) and the Workflow 2, 5, 6 and 7 queries; Org-Specific Setup; Tax Configuration; the Kit/Bundle, Product Configuration, Tiered Pricing and Account-Specific Pricing queries; and the longer tables and examples in Appendices A–D. Not restored in this release: parts of the 0.2.7 text (trigger attribution, the Asset flag) were corrected in 0.3.1, so the old text has to be checked against the packages before it comes back.

## [0.4.2] — 2026-11-26

### Added

- `kugamon-full-qtc-submgmt` skill — new **⚠️ Security: do not impersonate another user or contact** callout in `## Workflow 8: 2-way Quote Chat`, directly after the "Posting a message on behalf of a user (programmatic)" block. The DML pattern documented in that block stamps the displayed sender (`kugo2p__ParticipantName__c` and the Participant lookup) from whatever Participant row the acting user can reference, independent of who actually ran the DML. Only `CreatedById` carries the real actor, and most reviewers looking at the chat thread never see it — so the skill now treats cross-user posting as impersonation and refuses it.

  Hard rules the callout adds:
  1. Post only as the acting user's own Participant row (resolve by `kugo2p__ChatParticipant__r.kugo2p__User__c = UserInfo.getUserId()`); never reuse someone else's.
  2. Never post as a `Type = 'Contact'` participant from internal DML — external-contact messages come in through the Online Quote page on the contact's own session.
  3. Never "ghost-write" as a different internal user, even with a plausible reason. Post as the acting user with a note, or ask the real sender to post.
  4. `CreatedById` always reveals the real actor; the callout includes an audit SOQL.
  5. A service account posting on behalf of the system uses a dedicated `Type = 'Internal User'` participant tied to that service-account User, with a `ParticipantName__c` that makes the automation source obvious.
  6. If the user explicitly asks the agent to post as someone else, the agent declines and explains — no workaround negotiation.

### Changed

- Bumped skill version in `SKILL.md` frontmatter, `plugins/kugamon/.claude-plugin/plugin.json`, and `.claude-plugin/marketplace.json` from `0.4.1` to `0.4.2`.

### Notes

- Docs-only change — behavior change is on the agent's side, not in the Kugamon packages.
- No change to the package's own sharing / FLS; this is a guardrail layered into the skill to stop the agent from happily weaponising the DML path it documents.

## [0.4.1] — 2026-11-23

### Changed

- **License: MIT** (was proprietary, all rights reserved). Anyone may use, modify and redistribute the skills in this
  repository, including commercially, provided the license and copyright notice are preserved. The MIT license covers
  this repository only; the Kugamon managed packages keep their own commercial terms.
  - `LICENSE` replaced with the MIT text (© 2026 Kugamon LLC).
  - `license` field `Proprietary` → `MIT` in `plugin.json` and `marketplace.json`.
  - README: MIT badge, License section, repo-layout comment; the Contributing note no longer says the repo is private.
- Version `0.4.0` → `0.4.1` in `SKILL.md`, `plugin.json` and `marketplace.json`, so installed copies pick up the change.

### Notes

- No change to the skill's content. Every commit in the repository is Kugamon's own work, so no third-party notice applies.

## [0.4.0] — 2026-10-29

### Added

Kugamon Subscription Management **v7.1** (and v7.0) behaviour, read from the package source in the kuga_sub packaging org and checked against the kugo2p packaging org:

- **Version detection** — a Tooling API query on `InstalledSubscriberPackage` (filter on namespace client-side; the query cannot) and a table of what each kugo2p / kuga_sub version changes.
- **Contract, Subscription and Renewal actions** — every kuga_sub button with its page URL, and which ones have an API route (a field update) versus UI only.
- **Workflow 4a: Cancel a Subscription** — setting `kuga_sub__Status__c = 'Cancelled'` is the whole action. On v7.1 the trigger also cancels the Order Service Line (`kugo2p__CancelDate__c`, `kugo2p__CancelledQuantity__c`, `kugo2p__CancelReason__c = 'Subscription Cancelled'`), which makes Quote to Cash cancel that line's `Scheduled` invoice lines and service delivery schedules. Also: the renewal-opportunity decrement and its exact match rule, the expired guard, non-renewable lines, Subscriptions without an Order Service Line, child Subscriptions, the once-per-transaction / 200-record limit, and a verification query.
- **Workflow 4b: Cancel a Contract** — allowed statuses, the cascade (renewal opportunity Closed Lost; Subscriptions ending after today cancelled), what it blocks afterwards, and how cancelling an Approved or Released Order cancels its Subscriptions.
- **Workflow 4c: Merge Contracts** (v7.1) — the prerequisite (no Quote or Order on the current Contract's renewal opportunity), the four eligibility rules plus the merge-time check, read-only eligibility SOQL, everything the merge re-points, re-creates, moves and deletes, the Refresh Products step and its sharing caveat. UI only.
- **Workflow 4d: Refresh Products** — guards, which Orders and lines it rebuilds from, the v7.1 per-line exclusion of cancelled Order Service Lines (on Order Release too), and the empty-renewal case.
- Appendix A: `kuga_sub__Subscription__c.kuga_sub__ContractNumber__c` is a re-parentable Master-Detail (v7.1); `kuga_sub__Status__c` values (`Purchased`, `Provisioned`, `Cancelled`, restricted); the Order Service Line cancel fields.
- Four new Common Issues: a cancelled Subscription still billing; a cancelled Subscription returning after Refresh Products; no eligible Contracts to merge; a blocked merge.

### Changed

- 6-decimal pricing: `kuga_sub__Subscription__c.kuga_sub__PurchasePrice__c` is `Currency(12, 6)` from kuga_sub v7.0; the Subscription's MRR, ARR, Net Amount and Total Amount stay 2-decimal.
- Renewal Order automation (v7.0) takes contacts from the Contract on the renewal opportunity's standard Contract field, falling back to the Additional Account Detail.
- Skill version `0.3.1` → `0.4.0` in `SKILL.md`, `plugin.json` and `marketplace.json`.

### Notes

- Docs-only change. A separate fact-check against the source code found one wrong claim (a start date in the renewal match rule), which was corrected before release.

## [0.3.1] — 2026-10-27

### Fixed

- **Which package and trigger creates each Order Release record.** 0.2.7 said Subscriptions are created by the Order Service Line trigger and Assets by the Order Product Line trigger. The line-object split was right; the trigger attribution was not. Corrected from source in both packages (kugo2p in the kugo2p packaging org; kuga_sub in the kuga_sub packaging org with kugo2p v11.0 installed):
  - **Assets are created by kugo2p**, not kuga_sub — `SalesOrderHelper.CreateAssets`, called from the kugo2p **Order** trigger (after update) when the Order enters Approved or Released and has no Assets yet. This happens in every deployment mode, with or without kuga_sub.
  - **Contracts, Subscriptions and Renewal Opportunities are created by kuga_sub** (`KugamonHelper.createContract` → `createSubscription` → `createRenewalOpportunity`). The chain runs once per transaction from kuga_sub's Order, Order Product Line or Order Service Line after-update trigger, whichever completes it. kugo2p re-saves every order line on each status change, which is what fires kuga_sub's line triggers.
  - kuga_sub links the Assets in the same transaction (`Asset.kuga_sub__ContractNumber__c`, `Asset.kuga_sub__ParentSubscription__c`, `Subscription.kuga_sub__ParentAsset__c`, where applicable).
- **`kugo2p__CreateAsset__c` on APD is a picklist, not a checkbox.** Values: `Per Line` (one Asset per Order Product Line) and `Per Quantity` (one Asset per unit); blank = no Asset. Every "`CreateAsset__c = true`" reference was replaced.
- **Package Detection** no longer implies that Assets need kuga_sub.
- **Workflow 3: Order Release** is no longer labelled "HAS_KUGA_SUB = true only"; it now says what kugo2p creates in every mode and what kuga_sub adds.

### Added

- Order Release Trigger Map: new **RELEASE CHAIN**, **CONTRACT** and **UN-RELEASE / DELETE** sections; the **ASSET** section now covers `Per Line` / `Per Quantity` and when kugo2p deletes Assets (back to Draft/Sent, line or Order delete, Refresh Assets).
- Common Issues: "Order Release not creating Assets", and the kuga_sub release error for a `Per Quantity` parent product with a `Per Line` child or a child service that creates a Subscription.

### Changed

- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.3.0` to `0.3.1`.
- Bumped `plugins/kugamon/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` from `0.2.7` to `0.3.1` (they were not bumped for 0.3.0), so installed copies pick up the update.

### Notes

- Docs-only change. No behavior change in the skill's guidance on which line object produces what, and none in the packages.
- README unchanged — it has no per-skill version row and does not describe trigger attribution.

## [0.3.0] — 2026-10-09

### Added

- `kugamon-full-qtc-submgmt` skill — documents two new Kugamon Quote to Cash v11.0 feature areas:

  **1. Decimal price precision (6 decimals)**
  - New top-level section `## Decimal Price Precision (kugo2p v11.0+)` in `SKILL.md` listing every stored field widened to `Currency(12, 6)` and the **Formula (Currency)** fields that inherit 6-decimal precision from the stored fields they reference — including `kugo2p__DiscountSalesPrice__c` (label: "Effective Price") on quote lines, order lines, AND invoice lines, plus the full set of invoice-line formulas (`SalesPrice`, `LineAmount`, `NetAmount`, `TotalAmount`, `TaxAmount`, `VATAmount`, `LineDiscountAmount`, `BalanceDueAmount`). Clarifies that invoice-line **stored** currency fields (payments, applied-payment amount) stay at 2 decimals; the 6 decimals reach invoices via formulas, not stored fields. Also spells out what was NOT widened (payments, PricebookEntry, OpportunityLineItem, Opportunity roll-ups).
  - New Appendix A sub-section `### 6-Decimal Price Fields (v11.0+)` with the authoritative field matrix:
    - `kugo2p__SalesQuoteProductLine__c` — `ListPrice__c`, `SalesPrice__c`, `TierPrice__c`
    - `kugo2p__SalesQuoteServiceLine__c` — `ListPrice__c`, `SalesPrice__c`, `NonUpliftSalesPrice__c`, `UpliftPrice__c`, `TierPrice__c`
    - `kugo2p__SalesQuoteOptionalLine__c` — `ListPrice__c`, `SalesPrice__c`
    - `kugo2p__SalesOrderProductLine__c` — `ListPrice__c`, `SalesPrice__c`, `TierPrice__c`
    - `kugo2p__SalesOrderServiceLine__c` — `ListPrice__c`, `SalesPrice__c`, `NonUpliftSalesPrice__c`, `UpliftPrice__c`, `TierPrice__c`
    - `kugo2p__AccountPricing__c` — `Price__c`
    - `kugo2p__Tier__c` — `TierPrice__c`
    - `Asset` — `kugo2p__PurchasePrice__c`
  - Documents the new `kugo2p__PriceScale__c` picklist on `kugo2p__AdditionalProductDetail__c` (observed values `4`, `5`, `6`; blank = org default) and its sibling picklists `kugo2p__QuantityScale__c` and `kugo2p__ServiceTermScale__c`.
  - Updates Object Model Overview APD entry to flag the new scale picklists.
  - SOQL / DML guidance: do not round 6-decimal fields client-side; invoice-line **formula** currency fields render at 6 decimals via Formula (Currency) inheritance from the Order line, while invoice-line **stored** currency fields (AppliedPaymentAmount) stay at 2 decimals; opportunity amount roll-ups continue at their native precision.

  **2. 2-way Quote Chat**
  - New `## Workflow 8: 2-way Quote Chat (kugo2p v11.0+)` section covering the full data model:
    - `kugo2p__ChatParticipant__c` (key prefix `a0B`) — one row per internal User or external Contact authorized to chat on a quote, carries read-receipt state (`kugo2p__LastReadMessage__c`, `kugo2p__DateLastRead__c`).
    - `kugo2p__ChatMessage__c` (key prefix `a0H`) — one row per message, HTML body in `kugo2p__Body__c`, plain-text preview in `kugo2p__BodyPreview__c`.
    - Relationship diagram: Quote → Participants → Messages. The sender's identity + type live on the Participant, not the Message.
    - Internal chat on the Quote record and the external 2-way chat on the Online Quote page use the SAME two objects — only `kugo2p__ChatParticipant__c.kugo2p__Type__c` ('Internal User' vs 'Contact') distinguishes them.
    - Composite key `kugo2p__ParticipantKey__c = {QuoteId}-{UserOrContactId}` prevents duplicate participants.
    - Sample SOQL to read a full thread and to list participants with unread timestamps.
    - Programmatic send: resolve participant → insert message with `Body` (HTML) + `BodyPreview` (plain-text truncation) + denormalized `ParticipantName`.
  - Object Model Overview adds a new "Quote Chat (v11.0+)" sub-group listing both objects.
  - Appendix A adds field-reference tables for `kugo2p__ChatParticipant__c` and `kugo2p__ChatMessage__c`.
  - Appendix E (sample-data naming) adds both chat objects to Group B (AutoNumber, sequence-only): ChatMessage uses a 9-digit zero-padded sequence (e.g. `000000165`); ChatParticipant uses a `CP-` prefix (e.g. `CP-0000070`). DO NOT set `Name` on either.

### Changed

- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.7` to `0.3.0` (minor — new feature coverage, no behavior change to existing guidance).

### Verification

- Tooling-API `FieldDefinition` queries against the `kugamon.dev` org confirmed every 6-decimal stored field and every Formula (Currency) field on every object listed above.
- Live `kugo2p__ChatParticipant__c` and `kugo2p__ChatMessage__c` records in `kugamon.dev` confirmed the Type picklist values (`Internal User`, `Contact`), the composite ParticipantKey format, the HTML body / plain preview split, and the sequence formats (`CP-0000070`, `000000165`).
- Cross-referenced the Kugamon v11.0 "What's New" change log at https://help.kugamon.com/s/article/kugamon-quote-to-cash (sandbox push 10/02/2026, production push 10/16/2026).

### Notes

- Docs-only change in `kugamon-skills` — the behavior change lives in the Kugamon Quote to Cash v11.0 package itself.
- README unchanged — the current README has no per-skill version row to bump.
- SKILL.md 0.3.0 content pushed on the same date in a follow-on commit.

## [0.2.7] — 2026-05-24

### Fixed

- **Subscription and Asset creation are split by line-object** — earlier releases (notably 0.2.5 and 0.2.6) implied either could come from any line. The corrected rules are:
  - **Subscriptions** are created **only from Order Service Lines** (`kugo2p__SalesOrderServiceLine__c`). When `APD.kugo2p__Service__c = true` AND `Product2.kuga_sub__Track__c = true` ("Create Subscription"), the Order Service Line trigger generates a Subscription on Order Release.
  - **Assets** are created **only from Order Product Lines** (`kugo2p__SalesOrderProductLine__c`). When `APD.kugo2p__Service__c = false` AND `APD.kugo2p__CreateAsset__c = true`, the Order Product Line trigger generates an Asset on Order Release.
  - The two never mix: Order Service Lines never generate Assets, and Order Product Lines never generate Subscriptions — regardless of how the underlying flags are set.

### Sections updated

- `## Object Model Overview` — Product2 (4 fields), SalesOrderServiceLine, SalesOrderProductLine blocks now state the line-object split explicitly.
- `## Workflow 3: Order Release` — "What Gets Created" (Subscriptions, Assets blocks) and "Product2 (and APD) Flags for Order Release" table rewritten to make the Order Service Line ↔ Subscription and Order Product Line ↔ Asset pairing the headline.
- `## Apex Class Logic` — "Order Release Trigger Map" diagram restructured into three clearly-labeled sections: SUBSCRIPTION (Order Service Line trigger only), ASSET (Order Product Line trigger only), RENEWAL OPPORTUNITY (any line).
- `## Product Setup` → `### Setup Types` — driver-fields table now specifies the line-object each flag operates on; the "Label vs behavior" callout calls out the line-object split; the "What each type implies downstream" table no longer suggests services can create Assets or products can create Subscriptions.
- `## Appendix A` — "Order Line kuga_sub Fields" and "Product2 kuga_sub Fields" tables now use the Order Service Line / Order Product Line distinction.

### Changed

- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.6` to `0.2.7`.
- Bumped the README skills table row from `0.2.6` to `0.2.7` to match.

### Notes

- Docs-only change. No behavior change in the skill or the underlying package — the correction is purely to the documentation.
- Frontmatter, README, and CHANGELOG all bumped in the same commit.

## [0.2.6] — 2026-05-24

### Fixed

- **`kugamon-full-qtc-submgmt` skill — major Product2 / line-level field-semantics correction.** Multiple sections previously conflated three independent Order Release triggers. The corrected mappings are:
  - `Product2.kuga_sub__Track__c` (label: "Create Subscription") — generates a Subscription on Order Release, **but only for Services** (`APD.kugo2p__Service__c = true`). Products never generate Subscriptions, regardless of any flag.
  - `Product2.kuga_sub__Renewable__c` — triggers **Renewal Opportunity** creation on Order Release (NOT Subscription). Also drives the "Renewable" prefix on the Product Snapshot LWC setup label.
  - `kugo2p__AdditionalProductDetail__c.kugo2p__CreateAsset__c` — drives **Asset** creation on Order Release. Note: `kugo2p` namespace, on APD (not `kuga_sub`, not on Product2).
  - Line-level `kuga_sub__Track__c` (Order Line, Quote Line, OLI) — same "Create Subscription" semantics; propagated from `Product2.kuga_sub__Track__c`.
  - Line-level `kuga_sub__Renew__c` — revenue classification only (recurring MRR/ARR vs one-time NonRecurringRevenue). Does NOT create Subscriptions. See Appendix D.

### Changed

- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.5` to `0.2.6`.
- Bumped the README skills table row from `0.2.5` to `0.2.6` to match.

### Notes

- Docs-only change. No behavior change in the skill or the underlying package — the correction is purely to the documentation.
- Frontmatter, README, and CHANGELOG all bumped in the same commit.

## [0.2.5] — 2026-05-24

### Added

- `kugamon-full-qtc-submgmt` skill — new **Setup Types** sub-section in the existing `## Product Setup` section of `SKILL.md`. Documents the six possible Product Setup classifications that every Kugamon product resolves to:
  1. `{Term} {Unit} Service` (e.g. `12 Month Service`)
  2. `Renewable {Term} {Unit} Service` (requires `kuga_sub`)
  3. `Product` (non-shippable)
  4. `Shippable Product`
  5. `Renewable Product` (requires `kuga_sub`)
  6. `Renewable Shippable Product` (requires `kuga_sub`)
- The new sub-section includes: (a) a driver-fields table mapping the five fields that determine the type (`kugo2p__Service__c`, `kugo2p__DefaultServiceTerm__c`, `kugo2p__UnitofTerm__c`, `kugo2p__DisableShipments__c`, `kuga_sub__Renewable__c`), (b) a six-row classification table showing the exact field combinations behind each type, (c) the rule in plain English, and (d) a downstream-implications table showing what each type creates on Order Release.

### Changed

- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.4` to `0.2.5`.
- Bumped the README skills table row from `0.2.4` to `0.2.5` to match.

### Notes

- Docs-only change. No behavior change.
- Frontmatter, README, and CHANGELOG all bumped in the same commit (consistent with 0.2.4 practice).

## [0.2.4] — 2026-05-24

### Fixed

- `README.md` — Usage section examples used invented record-name prefixes that contradicted the naming conventions documented in Appendix E of `SKILL.md` (added in 0.2.3):
  - `Q-0042` (Quote) → `SQ-260519-0020461` (correct `SQ-{YYMMDD}-{0000000}` format).
  - `O-0099` (Order) → `SO-260521-0113570` (correct `SO-{YYMMDD}-{0000000}` format).
- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.3` to `0.2.4` — done in the same commit as the README and CHANGELOG updates per the lesson learned in 0.2.3 (prior releases claimed frontmatter bumps that never made it into the file).
- Bumped the README skills table row from `0.2.3` to `0.2.4` to match.

### Notes

- Docs-only change. No behavior change.

## [0.2.3] — 2026-05-24

### Added

- `kugamon-full-qtc-submgmt` skill — new **Appendix E: Name Field & Sample Data Conventions** in `SKILL.md`. Documents the `Name`-field behavior of every key transactional and master-data Kugamon object so that sample data is generated with the correct convention. Organized into four groups:
  - **Group A** — AutoNumber with date-stamped prefix: `kugo2p__SalesQuote__c` (`SQ-{YYMMDD}-{0000000}`), `kugo2p__SalesOrder__c` (`SO-{YYMMDD}-{0000000}`), `kugo2p__KugamonInvoice__c` (`INV-{YYMMDD}-{0000000}`). DO NOT set `Name`.
  - **Group B** — AutoNumber, sequence-only (7-digit zero-padded). Covers all line/junction objects (`SalesQuoteProductLine`, `SalesQuoteServiceLine`, `SalesQuoteAdditionalChargeCredit`, `SalesQuoteOptionalLine`, `SalesOrderProductLine`, `SalesOrderServiceLine`, `SalesOrderAdditionalChargeCredit`, `KugamonInvoiceLine`, `KugamonInvoiceAdditionalChargeCredit`, `OrderInvoiceRelationship`, `ShipmentLine`, `AppliedPayment`, `AdditionalProductDetail`, `ProductCost`) plus `Shipment`, and `ConfigurationOption` which uses a `CO-` prefix. DO NOT set `Name`.
  - **Group C** — `Text(80)` but overwritten by Kugamon Apex: `kugo2p__PaymentX__c` (set to `Payment for Order <SO#>` / `Payment for Invoice <INV#>`), `kugo2p__Payment_Method__c` (set to `<Card Brand> (<last 4>)`), `kugo2p__AdditionalAccountDetail__c` (mirrors `Account.Name`). DO NOT set `Name`.
  - **Group D** — `Text(80)`, user-supplied: line groups, invoice schedules, payment profiles, additional charges/credits, product catalogs/categories, tiers, tiered pricing, carriers, warehouses, tax locations, VAT, service delivery schedules, processor connections. DO set a meaningful `Name`.
  - Includes a "Common mistakes to avoid in sample data" checklist (don't invent your own prefix like `Q-…`, `QT-…`, `ORD-…`, `IN-…`, `INV2-…`, or `SQ-0001` without a date; the date portion is the org-local creation date; etc.).
- `SKILL.md` — Appendix A, Quote "Auto-Managed Fields" table: the `Name` row now shows the `SQ-{YYMMDD}-{0000000}` format inline and cross-references Appendix E.
- Background: a sample quote in an unrelated task had been created with the wrong `Name` convention. Appendix E documents the actual rules so future sample-data work follows them.

### Fixed

- `SKILL.md` frontmatter `version` was still `0.2.1` even though CHANGELOG entries for 0.2.1 and 0.2.2 both claimed the frontmatter had been bumped. Brought it up to `0.2.3` to match this release.

### Verification

- Tooling-API `FieldDefinition` metadata for every documented object (confirmed `Auto Number` vs `Text(80)` per object).
- Live sample records from the `kugamon.dev` org (Org ID `00D80000000cH27EAE`) across all four groups.

### Notes

- Docs-only change. No behavior change.

## [0.2.2] — 2026-04-23

### Fixed

- `kugamon-full-qtc-submgmt` skill — replaced remaining "Kugamon CPQ" references with the correct Kugamon package names. "Kugamon CPQ" is not one of the approved package names; the packages are Kugamon Quote to Cash (kugo2p), Kugamon Subscription Management (kuga_sub), and Kugamon Subscription Billing.
  - Object Model Overview heading: "kugo2p Objects (Kugamon CPQ — ~50 custom objects)" → "kugo2p Objects (Kugamon Quote to Cash — ~50 custom objects)".
  - Opportunity Fields > Strongly Recommended Fields (`AccountId`): "Required for Kugamon CPQ to work properly" → "Required for Kugamon Quote to Cash to work properly".
  - Appendix D: Renew Field Guide > Overview: "classification in Kugamon CPQ" → "classification in Kugamon Subscription Management" (`kuga_sub__Renew__c` is a kuga_sub field, so Subscription Management is the correct package reference).
- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.1` to `0.2.2`.

### Notes

- Copy-only changes. No behavior change.

## [0.2.1] — 2026-04-23

### Fixed

- `kugamon-full-qtc-submgmt` skill — corrected the umbrella product name in the skill's opening line. Changed "Full lifecycle skill for Kugamon RevOps for Salesforce functionality" to "Full lifecycle skill for Kugamon RevOps for Salesforce" so the umbrella product name is used exactly as specified, with no modifiers.
- `README.md` — updated the `kugamon-full-qtc-submgmt` description from "Manages the full Kugamon lifecycle" to "Manages the full Kugamon RevOps for Salesforce lifecycle" so the umbrella product name is used consistently.
- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.2.0` to `0.2.1`.

### Notes

- Copy-only changes. No behavior change.

## [0.2.0] — 2026-04-23

### Changed

- `kugamon-full-qtc-submgmt` skill — made the Opportunity pipeline forecasting field rule explicit and upfront:
  - Added a new "⚠️ CRITICAL: Opportunity Pipeline Forecasting Field" section near the top of `SKILL.md`, stating that when `HAS_KUGA_SUB = true` the skill MUST use `kuga_sub__Amount__c` for all Opportunity pipeline forecasting and MUST NOT use the standard Salesforce `Amount` field. Includes CORRECT vs WRONG SOQL examples.
  - Reinforced the same rule at the top of Appendix B (Amount Fields Guide) with a "🔑 Pipeline Forecasting Rule (read first)" callout.
  - Updated the Opportunity amount-fields table in Appendix B to flag the standard `Amount` field as "Do NOT use for forecasting when `HAS_KUGA_SUB = true`" and to mark `kuga_sub__Amount__c` as the authoritative forecasting field.
  - Promoted the forecasting rule to item #1 in the Amount Field Best Practices list.
- Bumped `kugamon-full-qtc-submgmt` skill version in `SKILL.md` frontmatter from `0.1.0` to `0.2.0`.

### Notes

- **Behavior change**: in subscription orgs, the skill now defaults to `kuga_sub__Amount__c` for pipeline forecasting queries, reports, and summaries. Non-subscription orgs (`HAS_KUGA_SUB = false`) are unaffected — the standard `Amount` field is still used as before.

## [0.1.0] — 2026-04-19

### Added

- Initial private release of the `kugamon-skills` repository.
- `kugamon-full-qtc-submgmt` skill — full Kugamon Quote-to-Cash and Subscription Management lifecycle support:
  - Supports CPQ, Q2C, SubMgmt, and Subscription Billing deployment modes.
  - Auto-detects which Kugamon packages (`kugo2p`, `kuga_sub`) are installed in the target org.
  - Handles opportunities, quotes, orders, order releases, invoices, payments, shipments, contracts, subscriptions, renewal opportunities, and assets.
- `README.md` with install, usage, and testing guidance.
- `LICENSE` — proprietary, all rights reserved.
- `.gitignore` for common OS, editor, and secret files.

### Notes

- Status: **in-testing**. Repository is private during the validation phase.
