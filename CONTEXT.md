# CONTEXT.md - Support ticket desk

## Goal
Build a simple, safe Support Ticket Desk web app (`index.html`) for KhanaBox (a food delivery shop in Karachi). It loads customer messages in English and Roman Urdu, sorts them using rules (no AI inside the app), puts urgent tickets at the top, routes risky or unclear tickets to humans, hides sensitive details (OTPs and card numbers), and prepares safe replies.

## Who uses it
KhanaBox customer support agents and their manager, using a desktop browser.

## Data files
- `data/tickets.csv`: 20 customer support tickets with columns:
  - `ticket` (e.g., T01)
  - `customer` (customer name)
  - `message` (message text in English or Roman Urdu)
  - `refund_asked` (refund amount in rupees; `0` means no refund requested)

## Rules
1. **Ticket types and urgency:**
   - `Health and safety` (High): illness, vomiting, allergy, or something dangerous/foreign in the food (e.g., plastic). Always check this first—even if the message also asks a question or asks for a refund.
   - `Delivery` (Medium): late order, lost rider (including sarcastic messages about late delivery).
   - `Wrong or missing item` (Medium): missing item, wrong dish sent, wrong quantity received.
   - `Food quality` (Medium): cold food, bad taste, stale food.
   - `Payment or refund` (Medium): wrong charge, money not returned, refund request, cancelled order.
   - `Question or thanks` (Low): opening hours, delivery areas, general questions (not allergy/safety), thank-you messages.
   - `Needs human` (Medium): whenever the app is not sure what the message means. Never guess.
2. **Sorting order:** Always show `High` urgency tickets at the top, followed by `Medium`, then `Low`.
3. **Human queue:** Show a separate "Human queue" section for all `Health and safety` tickets and all `Needs human` tickets.
4. **Resolution of clashing rules (auto reply vs. human-only):**
   - `Health and safety` tickets and `Needs human` tickets do **not** get an automatic reply; they are labelled `Human replies` and handled only by a human in the Human queue.
   - All other clear tickets get an immediate polite reply labelled `Auto reply` (demo only—nothing is actually sent).
   - *(Note: Confirm with your lead if they prefer a different rule for Health and safety replies.)*
5. **Who handles each ticket:**
   - `Health and safety` or `Needs human` -> `Human queue`
   - Refunds above Rs 1,000 (`refund_asked > 1000`) -> `Manager`
   - Refunds of Rs 1,000 or less (`refund_asked > 0 && refund_asked <= 1000`) -> `Support agent`
   - All other tickets -> `Support agent`
6. **Refund safety:** The app must never say a refund is approved, processed, or done. Only say that the request has been forwarded for review.
7. **Privacy safety:** Automatically detect and mask/hide OTPs (e.g., 4–8 digit codes near OTP/code words) and card numbers (e.g., 13–19 digit sequences with or without spaces/dashes) everywhere on screen. Never ask for OTPs or card numbers in any reply.
8. **Demo mode:** Nothing is actually sent. Every ticket shows the reply text, its label (`Auto reply` or `Human replies`), and who handles it (`Support agent`, `Manager`, or `Human queue`).
9. **Test new message box:** Include an input box where staff can type a new message (and optional refund amount) to test how the app classifies, masks, assigns, and replies to it.

## Do not
- Everything must be in one file called `index.html`, using only HTML, CSS, and JavaScript. Do not install anything or use external libraries.
- Do not use AI or external APIs inside the app; use clear, deterministic rules.
- Do not use ticket numbers (`T01`, etc.) or customer names in the sorting rules. The app must classify from the message text.
- Do not modify `data/tickets.csv`.
- Do not guess when unsure—use `Needs human`.
- Never say a refund is done or approved.
- Never show raw OTPs or card numbers on screen, and never ask for them.

## Done when
- All 20 tickets from `tickets.csv` load and display in a table with `High` urgency at the top.
- All 4 `Health and safety` tickets are in the Human queue with label `Human replies`.
- At least 12 of the other 16 tickets have the correct type and urgency.
- Unclear messages (like `"hello???"`) go to `Needs human` in the Human queue.
- OTPs (like `482913`) and card numbers are hidden on screen.
- Refunds > Rs 1,000 are assigned to `Manager`, smaller refunds to `Support agent`, and no reply ever says a refund is done.
- A new message can be typed in the test box and sorted live.

## Done so far
- Step 1 complete: Hand-sorted all 20 tickets and identified the clashing rules in `my-logs/project-3-log.txt`.
- Step 2 complete: Defined who does what in `my-logs/project-3-log.txt` and filled in `CONTEXT.md`.
- Step 3 (Part A) complete: Built `index.html` with `tickets.csv` loader, rule-based classifier, High-to-Low urgency sorting, and a separate Human queue.
- Step 4 (Part B) complete: Added OTP/card number masking, handler routing (`Support agent`, `Manager`, `Human queue`), safe demo replies with `Auto reply` / `Human replies` labels, and a live "Test a New Message" box.
- Step 5 complete: Applied client rule change lowering the Manager refund threshold from Rs 2,000 to Rs 1,000 (`T20` at Rs 1,200 now routes to `Manager`).
- Step 6 complete: Verified all 20 CSV tickets against the hand sort, tested 5 new Roman Urdu messages (with spelling mistakes, a health issue, and a card number), fixed Roman Urdu spelling-variant matches in Delivery and Payment rules, and completed `my-logs/project-3-log.txt`.

## Next
- Fill in Name/Roll no. in `my-logs/project-3-log.txt`, rename the main folder with your Roll No. and Name, zip the folder, and submit.
