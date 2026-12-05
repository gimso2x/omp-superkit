# Korean product QA: safety stops and dual-standard reporting

Read before choosing scenarios for a Korean product (Korean users, Korean auth/payment flows). A Korean-language report alone does not trigger this card.

## 1. Test identity and stop points

Use only the test identities, phone numbers, addresses and certificates the team supplied. Never enter a real resident registration number (주민등록번호), phone number, card or account number, password, or joint certificate (공동인증서). Payment, sign-up, ordering and posting need a separate grant.

| Environment / flow | Check up to |
| --- | --- |
| Production identity verification (본인인증) | The verification screen opening; passing it is unchecked |
| Production SMS code | Stop before requesting the code |
| CAPTCHA | Stop when the widget shows; do not solve or wait it out |
| Production payment | Stop at the payment-window entry button or before final confirmation |
| Joint certificate, secure keypad (보안 키패드) | Before certificate selection, or up to the keypad screen; never a real password |
| Approved staging mock auth / test payment | Complete, fail and return, within the test-data grant |
| Public address search | Test addresses only |

Record the stopped step and every later screen, confirmation and signature as unchecked. Third-party widgets (PG payment windows, identity providers) are still in scope for accessibility observation; split fixes into product integration code and provider widget. Blocked origins, iframes, out-of-browser windows and app switches the tool cannot drive are unchecked, not passed.

Popups, layers and app switches: check advance notice, popup-blocked guidance, window title, focus moved inside on open, focus returned on close, and preservation of entered values and progress. Authentication: record whether an alternative exists that does not rely only on memory, transcription or puzzles, and whether paste, autofill and password managers are allowed. Scenarios describe the task's access means and entry context only; never infer ability from age, disability or tone.

## 2. Observation limits

Viewport emulation is not a test of a real device, grip, on-screen keyboard occlusion, safe areas or screen reader. Judge touch from screenshots; check DOM, accessibility tree and focus technically. State the channel, evidence and how much real assistive technology was used. Verify the entered value at every step; after a failed submit, check that focus lands on the first error field, it is marked invalid, and the error message is programmatically associated.

## 3. Report KWCAG and WCAG separately

In each finding, give the KWCAG 2.2 item and the WCAG 2.2 success criterion in separate columns: number, title, version, source and confirmation status, result, screen and condition checked, and unchecked scope. Never let one standard's result stand in for the other.

Result values: fail / problem not observed / partial (reason) / no matching item / unchecked / unconfirmed. Say whether the item text was checked against the official source or a mirror. Severity P0-P3 follows user and product impact, not the required/recommended or A/AA level.

Contrast follows WCAG 1.4.3 (checklist E2); KWCAG 5.4.3's zoom relaxation is a separate judgment. A 24 CSS px target or a flash screening alone does not establish KWCAG conformance.

The report states coverage per screen and condition, and separates observed, inferred and unconfirmed. Make no user-ratio claims, standard-conformance certification or legal-compliance judgment. List the unchecked scope for screen reader, voice control, in-app, production auth/payment, and time limits (seconds). KWCAG citations for app screens are reference only.
