# CodeField

**Proposal · VPN-2162** (two-step sign-in). Waits for the design card; not built.

- **Code field:** one input, not 6 boxes (no new library). `inputmode="numeric"`, `autocomplete="one-time-code"`, `maxlength` 6 digits; shown in two groups of 3 ("123 456"), mono 22 px, height 48 (52 at 375). The phone opens its number keyboard and can fill the code. Paste works; spaces are removed.
- **Recovery-code field:** the same field in recovery mode, letters and digits, placeholder `xxxx-xxxx`; the dash is optional.
- **States:** empty + focus · typed · wrong (error text under the field) · busy (field off, button "Checking…").
- **Recovery codes, shown once:** a numbered list in 2 columns on `muted`, a warning banner ("Each code works once. You will not see them again."), Copy (all codes, one per line), the check "I saved them". The next button stays off until the check is on. Same block in setup step 3 and in the Two-step sign-in dialog.
- Never show a real code, key or QR code in a design. The QR code in the frames is a drawn pattern with an "Example" tag.
