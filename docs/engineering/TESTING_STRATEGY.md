# Testing and acceptance — PropView 360

Status: **cases defined; execution not yet recorded**. Use synthetic listings/embeds/inquiries and an approved EMI fixture. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| PV-F1-P / PV-F1-F | Listings/360 embeds | **Pass:** the operator publishes a valid listing with rights confirmation and an allowlisted HTTPS 360 embed; the 30-listing limit holds. | **Fail:** invalid/unapproved embed, arbitrary HTML or the 31st active listing leaves the listing unpublished; public/worker cannot edit/publish or read drafts; cross-workspace access is denied. |
| PV-F2-P / PV-F2-F | Illustrative EMI | **Pass:** the approved price/down-payment/rate/tenure/formula/rounding produces the expected EMI with assumptions and disclaimer. | **Fail:** invalid inputs/formula shows no EMI rather than a fabricated value; no bank/eligibility call occurs; public/worker cannot change settings; cross-workspace config is denied. |
| PV-F3-P / PV-F3-F | Public inquiries | **Pass:** a valid consented inquiry creates one lead linked to the listing with timestamp and approved fields. | **Fail:** missing consent, invalid/spam/rate-limited submission creates no lead; retry does not duplicate; inquirer cannot read other inquiries/board; anonymous admin is denied. |
| PV-F4-P / PV-F4-F | Lead board/export | **Pass:** the operator assigns/moves a lead through approved statuses with history and exports approved fields. | **Fail:** invalid transition/assignee or export failure leaves prior state unchanged/retryable; public/inquirer cannot view/assign/export; cross-workspace access is denied; formula cells are escaped. |

## Embed, EMI and lead checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including unpublish, re-publish after EMI changes and lead reopen.
- Test embed host/path allowlist, HTTPS, iframe restrictions, rights requirement and the 30-listing boundary.
- Hand-calculate EMI for at least one fixture and verify ranges, precision, rounding and disclaimer.
- Replay inquiry submissions and exports; confirm no duplicate lead/export and correct listing/EMI version snapshot.

## Security and operational checks

- Public sees only published listings/EMI and the inquiry form; operator-only lead/export functions are enforced server-side.
- Inquiry contact data is absent from logs/public pages; consent, retention and formula escaping are verified.
- Staging smoke, backup restore and one representative listing/embed/EMI/inquiry/lead/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-workspace access, embed-injection, EMI-integrity or data-loss defect is accepted. The builder/broker approves F1–F4, rights/embed/EMI/inquiry/export rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Listing/EMI evidence | Rights/embed validation, formula/version and expected vs actual EMI |
| Inquiry/lead evidence | Consent/idempotency, status/assignment history and export/retry |
| Handover | Accepted limitations, retention owner and client signatory |
