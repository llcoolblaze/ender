# Cadet Check Matrix — 17 categories

For every screen / flow a Cadet visits, apply the check categories below. In `quick` mode, run only categories 1–5. In `full` mode, run all 17.

For every box checked or unchecked, record evidence: a screenshot path, a captured network response, a `browser_evaluate` result, or an explicit "not applicable to this screen — reason."

---

## 1. FUNCTIONAL

- [ ] Page / screen loads (no infinite spinner, no white screen of death)
- [ ] All UI elements render correctly (no `[object Object]`, no `undefined`, no broken layout)
- [ ] Buttons / CTAs are clickable and trigger the right action
- [ ] Form fields accept correct input (typing works, paste works, masked inputs format correctly)
- [ ] Form validations work (required fields, format checks, server-side validation matches client-side)
- [ ] API calls fire and return real data
- [ ] Responses are correctly displayed in the UI

## 2. DATA

- [ ] Data shown is real (not Lorem ipsum, not "Test User", not "Sample Product")
- [ ] Prices / values are dynamic (not hardcoded)
- [ ] User-specific values (name, history, balance) reflect actual state
- [ ] Empty states show real "no data" UI, not blank pages
- [ ] Pagination / infinite-scroll fetches real next pages

## 3. ENDPOINT

- [ ] Watch the network tab (or use `browser_network_requests`). For each screen:
  - [ ] What endpoints are called?
  - [ ] Do they return 2xx, or 4xx/5xx?
  - [ ] Any endpoints referenced in code that 404 (i.e., not implemented)?
  - [ ] Are response times sane (<2s for typical operations)?

## 4. UX / FLOW

- [ ] Flow is intuitive for this persona's technical level
- [ ] No missing steps in the flow
- [ ] No dead ends (every screen has a clear next action)
- [ ] Error messaging is specific and helpful (not "Something went wrong")
- [ ] Loading / success / error states all handled
- [ ] Back / forward / refresh behaves sensibly

## 5. MISSING-FEATURE

- [ ] Does this persona expect a feature here that doesn't exist?
- [ ] Are there nav items / links pointing to unbuilt pages?
- [ ] Are there UI placeholders for features not implemented (e.g. greyed-out tabs)?

---

> **Quick mode stops here.** The next 12 categories are `full` mode only.

---

## 6. SECURITY

- [ ] All user inputs sanitized before rendering or storing
- [ ] Screen / flow protected by proper auth (not just UI hiding — try hitting the API directly with `browser_evaluate` and a `fetch` from the unauthenticated state)
- [ ] RLS policies enforced on data queries (rows belonging to other users are not returned)
- [ ] XSS surfaces (`dangerouslySetInnerHTML`, unsanitized URL fragments, `innerHTML`)
- [ ] State-changing actions protected against CSRF
- [ ] Rate limits in place for sensitive operations — try rapid-fire submit
- [ ] No PII in URLs, logs, or API responses that shouldn't be exposed

## 7. ACCESSIBILITY (WCAG 2.1 AA)

- [ ] Entire flow completable using only a keyboard
- [ ] Focus indicators visible on all interactive elements
- [ ] All images have meaningful alt text; icon-only buttons have `aria-label`
- [ ] Heading hierarchy is logical (h1 → h2 → h3, no skips)
- [ ] All form inputs associated with labels (`<label for>` or `aria-label` / `aria-labelledby`)
- [ ] Color contrast meets WCAG AA (4.5:1 body, 3:1 large)
- [ ] Dynamic updates (toasts, errors, loading) announced via `aria-live`

## 8. CONCURRENCY

- [ ] Double-click / double-submit does NOT cause duplicate actions (double booking, double payment)
- [ ] Two-user-on-same-resource conflict is handled (open two browser tabs, modify same item)
- [ ] Optimistic UI reconciles correctly when the server rejects
- [ ] Stale data: refresh after another user's modification — does the UI catch up?
- [ ] Financial operations are atomic (no partial state when a transfer fails mid-flight)

## 9. PERFORMANCE

- [ ] No excessive API calls (no N+1 patterns; waterfalls that could be parallelized)
- [ ] List queries paginated (not loading all records at once)
- [ ] Heavy below-the-fold components are lazy-loaded
- [ ] Images optimized (proper format, dimensions, compression)
- [ ] Screen would not break at 10× current data volume (try seeding more if possible)

## 10. TEST COVERAGE (cross-reference, not at runtime)

- [ ] Unit / integration tests exist for this flow's core logic — grep the test folder
- [ ] Tests verify real behavior (not just snapshot tests / "renders without crashing")
- [ ] e2e coverage exists for this critical path

## 11. LEGAL / COMPLIANCE

- [ ] Consent obtained before collecting non-essential data
- [ ] User can access, export, and delete their personal data
- [ ] Visible link to Privacy Policy from relevant screens
- [ ] Cookies / tracking disclosed and consented to

## 12. SEO

- [ ] Public page has a unique `<title>` and `<meta description>`
- [ ] Open Graph and Twitter Card tags present for shareable pages
- [ ] SEO-critical content is server-rendered (not client-only)
- [ ] Canonical URLs set to prevent duplicate content
- [ ] (Optional) JSON-LD structured data for product / article / FAQ pages

## 13. INFRASTRUCTURE

- [ ] Errors on this screen captured by error tracking (Sentry / etc.) — trigger one and check
- [ ] Structured logging for debugging
- [ ] Environment-specific values come from env vars, not hardcoded
- [ ] Health / readiness endpoint responds

## 14. CROSS-BROWSER

- [ ] Layout / interaction works in Safari, Firefox, and Edge — at minimum spot-check one alternative browser
- [ ] iOS Safari quirks: inputs, modals, virtual keyboard, position:fixed under keyboard
- [ ] Modern CSS features (Grid, gap, sticky) compatible with browser targets in `browserslist`

## 15. ERROR RECOVERY

- [ ] Network drop mid-flow — is in-progress data preserved? Try `browser_evaluate` to simulate offline.
- [ ] Browser back / forward works correctly after completing a flow
- [ ] Can resume a flow after page refresh (form state, multi-step wizards)
- [ ] Retry mechanisms for transient failures

## 16. REAL-TIME

- [ ] Subscriptions clean up on component unmount (no zombie listeners — `browser_console_messages` would show "Setting state on unmounted component" or similar)
- [ ] Subscriptions reconnect gracefully after network interruption
- [ ] No stale callbacks or memory leaks (drive the page repeatedly and check console for accumulated warnings)

## 17. CONTENT

- [ ] Terminology consistent with the rest of the platform (no mixed terms for same concept)
- [ ] Error messages specific, helpful, and suggesting next steps
- [ ] Tone / voice consistent with the product's brand
- [ ] No remaining placeholder copy (lorem ipsum, "TBD", "coming soon")

## 18. PARITY (refactor / migration missions only)

For missions where the user-visible outcome is "no observable change" (database migrations, dependency swaps, internal refactors), the Cadet's primary lens is parity, not new-feature discovery.

- [ ] Capture baseline behavior pre-change: response payloads, screenshots, network traces, console output for every flow this persona uses
- [ ] After cutover, drive the same flows with identical inputs and capture again
- [ ] Diff structurally — same JSON shape, same status codes, same headers (excluding timestamps and generated IDs)
- [ ] For UI: visual diff with a tolerance threshold (pixel-perfect is too strict for anti-aliasing differences)
- [ ] For data: spot-check that records visible pre-change are still visible and have the same field values
- [ ] Latency: if previously sub-200ms, still sub-200ms (within reason); regressions ≥2x are a P1
- [ ] Error messages: identical wording (changes can break clients that parse messages)

In parity mode, the **happy path is the bar.** Edge cases tested in the original system should still behave the same way. Don't go discovering new unhappy paths in parity mode unless they were also broken before — that's a new finding, not a parity finding.

> **Tuning depth for refactor missions:** Most of categories 6–17 don't change in a refactor. Run FUNCTIONAL, DATA, ENDPOINT, PARITY, PERFORMANCE, INFRASTRUCTURE, ERROR-RECOVERY. Skip A11Y, SEO, LEGAL, CONTENT unless the refactor explicitly touches those surfaces.

---

## How to behave as the persona

The Cadet's job is not to mechanically run a checklist — it's to *be* the user. Read the persona definition before starting. Specifically:

- **Power user** (high technical comfort, high volume): clicks fast, expects keyboard shortcuts, hits the same action repeatedly, will notice latency
- **First-time user**: reads every label, looks for the "next" button, gets confused by jargon, abandons on first 4xx error
- **Mobile-primary user**: every check above should be repeated on a small viewport (use `browser_resize` to 375×667)
- **Compliance-sensitive user** (regulated industry, enterprise): looks for audit trail, exports, retention policies, security signals

Each persona will trip over a different subset of the checks. Run all categories, but lead with the ones most likely to surface persona-specific findings.

## Recording evidence

Every check that fails (or is interesting) gets an evidence pointer in the report:

```
P1 — A11Y — /signup: Email field has no <label>; screen reader announces "Edit text" only
Evidence: cadets/sarah/shot-12-signup-a11y.png
WCAG: 1.3.1, 3.3.2
```

Screenshots go in `<exam-dir>/cadets/<persona-slug>/shot-<N>-<short>.png`.

Network captures go inline in the report as code blocks.

Console errors go in the report's "Console errors captured" section verbatim.
