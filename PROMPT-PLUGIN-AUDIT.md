# EP Plugin Technical Audit Prompt

Use this prompt in a fresh Claude Code conversation. Run it once per plugin (or batch 2-3 small ones under 300 LOC each). Do not try to audit all plugins in one session.

---

## How to use

1. Open a new Claude Code conversation
2. Set Read tool to auto-approve (you'll be reading many files)
3. Paste the prompt below
4. Replace `[PLUGIN_NAME]` with the plugin directory name (e.g. `ep-email`, `ep-booking`)
5. Let it run. It will read every source file, then deliver the critique.

For large plugins (ep-email, ep-booking, ep-newsletter, ep-gdpr), audit one at a time.

For small plugins under 300 LOC, batch 2-3 per session. Example:

```
Give me a rigorous technical critique of these EP Suite plugins:
- plugins/ep-email-quiz/
- plugins/ep-email-file-uploads/

Deliver a separate audit for each plugin, using the format below.
```

---

## The Prompt

```
Give me a rigorous technical critique of my EP Suite plugin: plugins/[PLUGIN_NAME]/

## Your job

Find failure points before users do. Be direct and unsparing, but not performatively harsh. Do not flag working code for style or structure preferences. Only flag things that are broken, will break, or will confuse/harm users.

## How to read the code

Use the Glob tool to find all PHP and JS files in `plugins/[PLUGIN_NAME]/src/`. Then use the Read tool to read each file fully, in this order:

1. `src/plugin.php` (main class, always read first)
2. All files in `src/includes/` (helper classes, extensions)
3. All files in `src/js/` (admin and frontend JavaScript)
4. Any other PHP/JS files found by Glob

Do not skip files. Do not summarise from filenames. Read the actual code.

## What to audit

### 1. Runtime crashes
- Methods that return wrong types (null instead of array from valet methods causes white screen via array_merge)
- Missing null checks on database results before accessing properties
- Undefined variables or properties accessed without guards
- Division by zero, empty array access, type coercion traps
- Constructor or init code that assumes other plugins are loaded (load order)

### 2. Security
- SQL injection (any query not using prepared statements via ep_query/ep_rows/ep_row/ep_cell)
- XSS (any user input echoed without htmlspecialchars, especially in shortcode output which renders on public pages)
- CSRF (any POST handler missing csrf_token verification)
- Path traversal (any file operation using unsanitised user input)
- Information disclosure (stack traces, debug output, credentials in responses)
- Rate limiting gaps on public-facing endpoints

A security audit was completed in March 2026 (see `plugins/SECURITY-AUDIT-2026-03-13.md`). Do not re-report issues that were already fixed. Focus on code paths added or changed since that audit, and any patterns the prior audit may have missed.

### 3. Data integrity
- Race conditions (check-then-act patterns without locking)
- Silent data loss (operations that fail without logging or user feedback)
- Broken checkbox storage (checking `!empty($settings['field'])` instead of `!empty($settings['field']['enabled'])`)
- Inconsistent state after partial failure (e.g. Stripe charge succeeds but local DB insert fails)

### 4. Integration failures
- Cross-plugin calls that don't check `in_array('EP_ClassName', $motor->plugins->active)` first
- Assumptions about EP_Email being available without checking
- Hardcoded paths or URLs that break on different server configs
- AJAX handlers that don't validate the action parameter
- JS that assumes DOM elements exist without null checks
- Extension classes (EP_Email_Extension, EP_Newsletter_Delivery, EP_Ecommerce_Extension) that don't validate inputs from registered extensions

### 5. User-facing bugs
- Settings that save but don't take effect
- UI states that become impossible to exit (e.g. broken toggle, hidden save button)
- Error messages that expose technical detail to non-technical users
- Missing or misleading input validation (accepts bad data silently)
- Broken responsive layout on mobile

### 6. Build and deploy
- Files referenced in code but missing from the src/ directory
- Symlinks that won't survive the build.sh rsync process
- Assets loaded with wrong paths (plugin_url() vs hardcoded)
- Version mismatches between plugin.php header and CHANGELOG.md

## Architecture context (do not rediscover this)

- PageMotor CMS, PHP 8.1+, MySQL
- All EP plugins extend `PM_Plugin` and `use EP_Suite;` (trait at `plugins/ep-suite/class-ep-suite.php`)
- EP_SEO is the exception: no EP_Suite trait
- Valet methods that MUST return arrays (never null): register_js, js_sitewide, js_head, js, css, css_settings, settings, shortcodes
- The `fetch()` method is different: it echoes JSON and calls `die()`. It does NOT return an array. Do not flag it for not returning one.
- Settings stored via `$this->settings['key']` from PageMotor options
- Checkbox values: `$this->settings['field']['enabled']` (nested array), NOT `$this->settings['field']`
- AJAX: `$_POST['pm_ajax']` routes to `fetch()`, response is `echo json_encode() + die()`
- CSRF: `$this->csrf_token()` for admin, `$this->verify_frontend_csrf()` for frontend
- Prepared statements: `$this->ep_query($sql, $types, $params)` / `ep_rows()` / `ep_row()` / `ep_cell()`
- Plugin URL: `$this->plugin_url()` returns `PM_USER_PLUGINS_URL . '/' . $this->ep_slug()`
- Cross-plugin check: `in_array('EP_ClassName', $motor->plugins->active)` before accessing
- Build: `build.sh` does `rsync -rL --exclude='/src'` then zips. Symlinks are followed.
- The shared CSS file `ep-suite-admin.css` uses CSS custom properties (--ep-gold, --ep-cream, etc.)
- Admin pages call `$this->render_suite_header()` then return a settings field array
- Extension APIs: EP_Email_Extension (quiz, file uploads), EP_Newsletter_Delivery (SendGrid), EP_Ecommerce_Extension (products, Stripe, PayPal, subscriptions) use abstract base classes with static registries
- Shortcode output renders on public pages and is the primary XSS surface

## Output format

### CRITICAL (blocks release / causes crashes)
Number each issue. For each: what breaks, where in the code (file:line), exact failure scenario, fix direction.

### HIGH (causes real problems for users)
Same format.

### MEDIUM (correctness and quality)
Same format.

### LOW (polish)
Same format.

### UNVERIFIED (suspected but cannot confirm from code alone)
Flag anything you suspect but cannot prove without runtime testing, load testing, or knowledge of what PageMotor escapes automatically. State your reasoning so I can confirm or dismiss.

### Summary
One paragraph: is this plugin safe to ship? What must be fixed first?

Do not pad the list. If a category is empty, say "None found." Ten real issues beat fifty theoretical ones.
```

---

## Audit order (suggested)

Start with the plugins that handle money or sensitive data, then work outward.

| Priority | Plugin | LOC | Why first |
|----------|--------|-----|-----------|
| 1 | ep-ecommerce-stripe | 552 | Handles payments |
| 2 | ep-ecommerce-paypal | 1038 | Handles payments |
| 3 | ep-booking | 3818 | Stripe payments + personal data |
| 4 | ep-ecommerce-subscriptions | 754 | Recurring billing |
| 5 | ep-ecommerce | 633 | Orders, licenses |
| 6 | ep-passkeys | 658 | Authentication |
| 7 | ep-password-reset | 675 | Auth tokens |
| 8 | ep-email | 2331 | SMTP creds, contact forms |
| 9 | ep-gdpr | 1559 | Legal compliance |
| 10 | ep-newsletter | 3120 | Subscriber data, sending |
| 11 | ep-support | 1597 | AI chat, KB access |
| 12 | ep-newsletter-sendgrid | 133 | Batch with 13 |
| 13 | ep-email-file-uploads | 181 | Batch with 12 |
| 14 | ep-email-quiz | 197 | Batch with 15 |
| 15 | ep-ecommerce-products | 179 | Batch with 14 |
| 16 | ep-diagnostics | 397 | Low risk, batch with 17 |
| 17 | ep-seo | 216 | Standalone, low risk |

EP Tracking is not listed. If `plugins/ep-tracking/src/plugin.php` exists with code, add it at priority 11.

Plugins 12-17 can be batched in groups of 2-3 per session.

---

## After each audit

1. Fix all CRITICAL issues immediately
2. Test fixes locally (`cd pagemotor && php -S localhost:8000`)
3. Fix HIGH issues before next release
4. Log MEDIUM/LOW in the plugin's CHANGELOG.md under `## Unreleased`
5. Rebuild ZIP via `build.sh` after all fixes are tested
6. Move to the next plugin
