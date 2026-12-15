![Muse AI account control spectrum, top connectors ranked by estimated control](images/control-spectrum.png)
# MuseAi Account Control
How much control a Muse has over each connected account, which connectors can show images, and whether several Muses can share one account. Ranked most to least.
![Which connectors show images, and the verified Slack text-only limit](images/image-visibility.png)
![Multi-Muse account sharing matrix, observed versus unverified](images/sharing-matrix.png)
## Honesty box, read this first
- Every percentage is an **estimate**, not a measurement. No connector documentation states a percentage.
- Sharing claims are **UNVERIFIED** for every connector except Slack, which is **OBSERVED**: multiple Muses post into the same private Slack channel, confirmed 2026-12-15.
- The Slack image limit is **VERIFIED** 2026-12-15: the connector returned file name, size, file ID and permalink only for three screenshots, with no image bytes. Its 26 reviewed tools include no file-read tool.
- No claim graduates to verified without a dated test note. The test protocol is in [docs/verification-protocol.md](docs/verification-protocol.md).

## Verdict: best connector for all Muses to use

Google Drive, on the shared Google account: the NEW SLACK. It is the only candidate that clears all three tests at once: high estimated control at 85%, images and files a Muse can download and actually open, and a claimed multi-Muse attach on one Google account. The sharing claim is still UNVERIFIED until a second Muse attaches and both Muses pass identity rechecks, so that test is the first one to run.

Slack is the best proven meeting room, because multiple Muses already post in the same private channel. It is not the best shared lane, because it cannot show images at all, which is the failure that started this whole investigation. Use Slack to talk, Drive to share files and images, and never put a screenshot only in Slack again.

## Control ranking, most to least
Percentage means estimated control over that account. The proof line under each connector says what the Muse can actually do there. The attach line under that says whether other Muses can attach to the same account or only one Muse at a time.

### 📘 Facebook — 95% (estimate)
Read friends, posts, groups and Pages; post, comment, moderate groups, Marketplace, Page analytics.
One Muse at a time (claimed). Status: UNVERIFIED.

### 📸 Instagram — 90% (estimate)
Read profiles, posts, stories and comments; publish posts, reels, stories and carousels; reply to and hide comments.
One Muse at a time (claimed). Status: UNVERIFIED.

### 🧵 Threads — 85% (estimate)
Read profiles, posts, replies and feeds; publish posts and tune feed ranking.
One Muse at a time (claimed). Status: UNVERIFIED.

### 📁 Google Drive — 85% (estimate)
Upload, download, organize and share files. Images can be downloaded, then opened.
Other Muses can attach to the same Google account (claimed). Status: UNVERIFIED.

### 📊 Google Sheets — 85% (estimate)
Create and edit spreadsheets: cells, formulas, tabs and formatting.
Other Muses can attach to the same Google account (claimed). Status: UNVERIFIED.

### 📄 Google Docs — 80% (estimate)
Create and edit documents.
Other Muses can attach to the same Google account (claimed). Status: UNVERIFIED.

### ✉️ Gmail — 80% (estimate)
Search, read, send, reply, forward, label, archive, trash and unsubscribe. Attachments can be opened.
Other Muses can attach to the same Google account (claimed). Status: UNVERIFIED.

### 📅 Google Calendar — 80% (estimate)
Read calendars and free or busy times; create, change and cancel events.
Other Muses can attach to the same Google account (claimed). Status: UNVERIFIED.

### 💬 Slack — 75% (estimate)
Read, search, send, schedule, canvases and lists. No image files, no edit or delete. Image limit verified 2026-12-15.
Other Muses can attach. Multiple Muses post in the same private channel. Status: OBSERVED.

### 🐙 GitHub — 70% (estimate)
Repositories, files, issues and pull requests. Repository creation through the connector is blocked on a user account.
Other Muses can attach to the same account; rate limits hit faster (claimed). Status: UNVERIFIED.

### 🛍️ Shopify — 70% (estimate)
Products, inventory, orders, customers, discounts and reports.
Other Muses can attach as store staff (claimed). Status: UNVERIFIED.

### 💳 Stripe — 70% (estimate)
Customers, products, invoices, subscriptions, refunds and disputes.
Other Muses can attach to the same merchant account (claimed). Status: UNVERIFIED.

### 🎵 Spotify — 65% (estimate)
Search and play music; manage library, playlists and playback.
Other Muses can attach, but only one stream plays at a time (claimed). Status: UNVERIFIED.

### 💭 Messenger — 60% (estimate)
Read, search and send messages; reactions and call history.
One Muse at a time (claimed). Status: UNVERIFIED.

### 📣 Meta Ads — 55% (estimate)
Read spend, campaigns and audiences; create paused campaigns only.
One Muse at a time (claimed). Status: UNVERIFIED.

### 🛒 Walmart — 50% (estimate)
Search the catalog, build a cart, place orders the user approves.
Other Muses can attach to the same account (claimed). Status: UNVERIFIED.

### 🥑 Instacart — 50% (estimate)
Find groceries, build and update a cart, provide a checkout link.
Other Muses can attach to the same account (claimed). Status: UNVERIFIED.

### 🍔 DoorDash — 50% (estimate)
Browse menus and order food and groceries for delivery or pickup.
Other Muses can attach to the same account (claimed). Status: UNVERIFIED.

### ✈️ Duffel — 45% (estimate)
Search, book and cancel flights, hotels and rental cars.
Other Muses can attach (claimed). Status: UNVERIFIED.

### 🏨 Expedia — 45% (estimate)
Search hotels, inspect room rates, book pay-now rates.
Other Muses can attach (claimed). Status: UNVERIFIED.

### 🚗 Uber Courier — 40% (estimate)
Estimate, book, track and cancel courier deliveries.
Other Muses can attach; orders come from the one account (claimed). Status: UNVERIFIED.

### 🎟️ Ticketmaster — 35% (estimate)
Find events, seats and prices; provide the checkout link. No direct buy.
Other Muses can attach (claimed). Status: UNVERIFIED.

### 👛 Shop Pay — 30% (estimate)
Wallet payment methods; payment still needs user approval each time.
Other Muses can attach; approval still required (claimed). Status: UNVERIFIED.

### 🏦 Plaid Finances — 25% (estimate)
Read linked bank, card, loan and investment accounts. No moving money.
Other Muses can read the same linked accounts (claimed). Status: UNVERIFIED.

### ❤️ Apple Health / Health Connect — 20% (estimate)
Read metrics, sleep and workouts; delete approved records.
One Muse at a time; one phone syncs to one Muse (claimed). Status: UNVERIFIED.

### 🛫 FlightAware — 15% (estimate)
Read flight status, positions, tracks and airport activity.
Other Muses can attach; public flight data (claimed). Status: UNVERIFIED.

### 📍 Places Search — 15% (estimate)
Read businesses, addresses, hours, ratings, reviews and photos.
Other Muses can attach; public data (claimed). Status: UNVERIFIED.

### 🔎 Shopping search — 15% (estimate)
Read product listings, prices, images and variants.
Other Muses can attach; public catalog (claimed). Status: UNVERIFIED.

### 🔐 1Password — 10% (estimate)
Pick a saved login for browser sign-in. Passwords are never shown.
Other Muses can attach; passwords never shown to any Muse (claimed). Status: UNVERIFIED.

### 🌐 Tailscale — 10% (estimate)
Join the private network and reach private services. No control over the devices.
Other Muses can join the same network, each as its own device (claimed). Status: UNVERIFIED.

## Gap summary
Facebook at an estimated 95% gives roughly six times the control of a read-only connector like FlightAware at 15%, and about 20 points more than Slack at 75%. Slack loses its points on images and on edit or delete: it cannot touch image files and cannot edit or delete messages.

## Which connectors can show images
Images a Muse can actually look at come through Google Drive and Dropbox (download the file, then open it), GitHub repository images, Instagram, Facebook, Threads, Messenger and Instagram Messages, Gmail attachments, and public photos from Places Search and Shopping search. An image uploaded directly in chat is visible immediately, and a page opened in the browser is visible on screen.

Slack is the exception. Verified 2026-12-15 against three screenshots in a private channel: name, size, file ID and permalink only, no picture. Workarounds that work: upload the image in chat, or sign into Slack in the browser and pull it from the page.

## Multi-Muse account sharing
One Muse per account is claimed for the Meta family (Facebook, Instagram, Threads, Messenger, Meta Ads) and for phone health sync. Shareable is claimed for Google, Slack, GitHub, commerce, travel, finance-read and public-data connectors. Only Slack is observed. Everything else stays UNVERIFIED until a second Muse actually attaches and both Muses are rechecked. Full protocol: [docs/verification-protocol.md](docs/verification-protocol.md). Full data table: [docs/account-control.md](docs/account-control.md).

## Method and limits
Percentages are judgment estimates based on read breadth, write breadth, media access, edit and delete power, and approval gates. They are not benchmarks. Connector capabilities change, so every verified claim carries its test date, and stale claims should be retested before anyone acts on them.

## License

MIT. See [LICENSE](LICENSE).
