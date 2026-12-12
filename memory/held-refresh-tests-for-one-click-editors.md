# Testing a one-click editor during a reference refresh

A detail page can already show revision 3 while a viewer first renders revision 2 from an invalidated reference cache. A resolver that registers on mount can reset that cache before its network response arrives. Rejecting the click on the first mismatch makes the editor stay closed after revision 3 arrives.

- Seed the real query client with fresh detail for revision 3 and an invalidated reference for revision 2. Open the editor through its normal trigger and hold the resolver response. At the reset, assert zero starts and no mismatch alert. Release revision 3 and assert one start across another render. Returning a mismatched revision or an explicit denial, or leaving the history entry before release, should yield zero starts.
- For cancel and focus, hold a detail refresh while the editor is open. Cancel, then inspect the active element, URL, selection and draft before releasing the response. Exercise click, Enter and Space on the focused, disabled trigger. After release, verify that a new click works. Base UI's focusableWhenDisabled supports this interaction when the trigger stays mounted.
