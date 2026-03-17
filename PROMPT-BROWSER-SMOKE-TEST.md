# EP Plugin Browser Smoke Test Prompt

Run this after the code audit (PROMPT-PLUGIN-AUDIT.md) and after fixes have been deployed. This is Phase 2: verifying the UI works as a real user would experience it.

Use with the Claude Chrome extension on a live or staging site.

---

## Prerequisites

1. All CRITICAL and HIGH fixes from the code audit are deployed
2. You are logged into the PageMotor admin as an administrator
3. The site has multiple EP plugins active (the more the better, cross-plugin failures only surface when plugins coexist)
4. Keep a second browser tab open on the site's public homepage (for shortcode output tests)

---

## The Prompt

```
I'm going to walk you through a smoke test of my EP Suite plugins on this PageMotor admin site. I need you to perform each test below, report exactly what you see, and flag anything that looks broken.

Do not guess or assume. Only report what is visible on screen.

## Ground rules

- If a page shows a white screen or PHP error, that is CRITICAL. Screenshot it and stop testing that plugin.
- If a success message appears but the value didn't actually persist after reload, that is HIGH.
- If something looks visually broken (overlapping elements, text cut off, buttons off-screen), that is MEDIUM.
- If something works but the UX is confusing (unclear label, misleading message), that is LOW.
- If you are unsure whether something is a bug or intentional, flag it as UNSURE with what you see.

## Test 1: Plugin settings pages load

For each EP plugin listed in the admin sidebar or plugin nav bar, click into its Settings page and confirm:
- [ ] The page loads without errors or white screen
- [ ] The EP Suite header appears (dark bar with gold "EP" mark, plugin name, version badge)
- [ ] The nav bar shows other active EP plugins as clickable pills
- [ ] Section groups are visible and can be expanded/collapsed
- [ ] The Save button is visible (sticky at top)

Report which plugins pass and which fail. If any fail, describe exactly what you see.

## Test 2: Settings save and persist

Pick one plugin with text inputs (EP Email is ideal). Then:
1. Expand a settings section
2. Change a text field to a distinctive test value (e.g. change "From Name" to "SMOKE TEST 123")
3. Click Save
4. Wait for the "Settings saved" confirmation
5. Reload the page (hard refresh, Ctrl+Shift+R)
6. Check if the value is still "SMOKE TEST 123"

Report: did the value persist? If not, which field and which plugin?

Repeat with a checkbox field:
1. Find a checkbox that is currently unchecked
2. Check it and save
3. Reload
4. Is it still checked?
5. Uncheck it and save
6. Reload
7. Is it unchecked?

Report the results.

## Test 3: Empty and junk input handling

On the same plugin settings page:
1. Clear a required-looking field (e.g. SMTP host) and save. Does it accept empty? Does it warn?
2. Paste this into a text field: `<script>alert('xss')</script>` and save. After reload, does an alert box appear? (If yes, that is CRITICAL.)
3. Paste an extremely long string (500+ characters) into a short text field and save. Does anything break?

Report what happens for each.

## Test 4: Cross-plugin navigation

From any EP plugin's settings page:
1. Click each plugin name in the EP Suite nav bar
2. Confirm each one navigates to the correct plugin's settings page
3. Check that the clicked plugin's nav pill is highlighted as active

Report any nav links that fail, go to the wrong page, or show errors.

## Test 5: AJAX features

Test any interactive features that don't require a full page reload:

**EP Email (if active):**
- Click "Test Connection" in the SMTP section. Does it respond?
- Click "Send Test Email" with a valid address. Does it report success or failure?
- Click "Check DNS Records" in the Deliverability section. Does it show results?

**EP Booking (if active):**
- Open the Bookings dashboard tab. Does data load?
- Try the date filter. Does it respond?

**EP Support (if active):**
- Does the health check section show plugin statuses?

For each, report: did the feature respond? Was the response sensible? Did anything hang or error?

## Test 6: Public shortcode output (switch to the public tab)

Navigate to a public page that contains EP plugin shortcodes (contact form, booking form, etc.). Check:
- [ ] The form renders correctly (fields visible, labels present, submit button works)
- [ ] The form is usable on mobile viewport (resize browser to 375px width)
- [ ] Submitting an empty form shows validation errors (not a white screen)
- [ ] No JavaScript errors in the browser console (open DevTools > Console)

Report which forms you tested and what you found.

## Test 7: Dependency resilience

This test checks what happens when a required plugin is missing. Only do this on a dev/staging site, not production.

1. Go to Admin > Manage Plugins
2. Deactivate EP Email (the most depended-on plugin)
3. Navigate to EP Booking settings (if active). Does it load? Does it show a helpful message about EP Email being required, or does it crash?
4. Navigate to EP Newsletter settings (if active). Same check.
5. Reactivate EP Email immediately after testing.

Report: did dependent plugins crash or degrade gracefully?

## Test 8: Dark mode (if EP Admin Theme is active)

1. Go to Admin > Theme > Design
2. Switch Colour Mode to Dark
3. Save
4. Check: did the entire admin switch to dark colours?
5. Navigate to an EP plugin settings page. Is it also dark?
6. Check the public site. Is it unaffected? (It should be. Admin theme should not touch the frontend.)
7. Switch back to Light and save.

Report any visual issues in dark mode.

## Output format

Organise your findings by severity:

### CRITICAL
Crashes, white screens, XSS execution, data loss.

### HIGH
Values not persisting, AJAX features failing, forms not submitting.

### MEDIUM
Visual bugs, layout issues, confusing UX.

### LOW
Minor polish, unclear labels, cosmetic inconsistencies.

### UNSURE
Things that might be bugs or might be intentional. Describe what you see.

### All clear
List the tests that passed without issues so I know they were actually run.
```

---

## After the smoke test

1. Cross-reference findings with the code audit. Browser bugs often trace back to the same root cause.
2. Fix CRITICAL and HIGH issues, redeploy, re-run the failing tests only.
3. MEDIUM and LOW go into CHANGELOG.md under `## Unreleased`.
