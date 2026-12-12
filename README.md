# ColocTN — Sprint 1 prototype

Open `index.html` in a modern browser (or use the VS Code Live Server extension). No build or server is required.

## Proposed demo checklist

| Story | Where to test |
|---|---|
| US1 Create account | `register.html` — required fields, email and password confirmation are checked; account is saved locally. |
| US2 Log in | `login.html` — use the account just created; incorrect credentials show an error. |
| US3 Publish a room | `publish-room.html` — submit required room fields; the new room persists in local storage. |
| US4 View room list | `listings.html` — browse six Tunisian sample listings plus published rooms. |
| US5 Filter by price | `listings.html` — use Min. / Max. TND; a no-results state is provided. |
| US6 Filter by zone | `listings.html` — choose a city location. |
| US7 View room details | Open any “View details” link. |
| US8 Contact owner | On each room details page, complete the contact form. |

### Sprint 2, Sprint 3 and added features

1. Register and log in, then publish a room. Open **My listings** to edit it and test both choices in the delete confirmation dialog.
2. Open your published room from listings, schedule a future visit while logged in as a different demo account, then log in as the owner to manage it from **Visit requests**.
3. Use **Pay rent** on a room page. Any valid demo card number not ending in `0` succeeds; a number ending in `0` demonstrates a failed payment. Confirm results in **My payments**.
4. Save and remove a room with the heart icon; confirm it persists in **Favorites** after a refresh.
5. Browse **Roommates**, open a profile and test the simulated contact form. Use **My profile** to save your own student-profile data.

All data, including payments and visit requests, is intentionally browser-local for this front-end prototype. Payments are simulations only; no financial information is transferred. Clear site data/local storage to reset it.
