# StreamHub User & Administrator Guide

StreamHub is a streaming hub for organizing, sharing, and watching your favorite web streaming sites and IPTV (M3U/M3U8) playlists across **phones, tablets, Android TV, and web browsers**.

* **No account required** to browse and watch the curated public list or community-published playlists.
* **Free Google sign-in** unlocks personal playlists, M3U/IPTV management, private invite links, publishing requests, and direct support replies.
* **Administrators** get a dedicated console to curate the public list, review community submissions, monitor users, reply to bug reports, and publish app updates or maintenance notices.

---

## Table of Contents

### For End Users
1. [Getting Started (No Login Required)](#1-getting-started-no-login-required)
2. [Accounts & Personal Dashboard](#2-accounts--personal-dashboard)
3. [Managing URL / Link Playlists](#3-managing-url--link-playlists)
4. [Sharing Playlists with Invite Links](#4-sharing-playlists-with-invite-links)
5. [M3U / IPTV Playlists & Player](#5-m3u--iptv-playlists--player)
6. [Built-in Web Browser & Playback Tools](#6-built-in-web-browser--playback-tools)
7. [Browsing History & Session Resume](#7-browsing-history--session-resume)
8. [Settings, Updates & Support](#8-settings-updates--support)
9. [Using StreamHub on Android TV](#9-using-streamhub-on-android-tv)
10. [Web App Differences & Limitations](#10-web-app-differences--limitations)

### Permissions
11. [Who Can Do What](#11-who-can-do-what-enforced-by-firebasedatabaserulesjson-106-automated-checks)

### For Administrators
12. [Accessing the Admin Console](#12-accessing-the-admin-console)
13. [Real-Time Alerts & Dashboard Notifications](#13-real-time-alerts--dashboard-notifications)
14. [Managing the Public List](#14-managing-the-public-list)
15. [Monitoring Users](#15-monitoring-users)
16. [Reviewing Community Publish Requests](#16-reviewing-community-publish-requests)
17. [Handling Error Reports & Replies](#17-handling-error-reports--replies)
18. [App Updates & Maintenance Mode](#18-app-updates--maintenance-mode)
19. [Admin Shortcuts Across the App](#19-admin-shortcuts-across-the-app)

---

# Part 1: End-User Guide

## 1. Getting Started (No Login Required)

When you first open StreamHub, you can accept the welcome and terms prompt to land directly on the **Home** screen.

On the Home screen you can:

* **Browse the Public List** — Curated streaming sites grouped neatly by category.
* **Explore Community Playlists** — Read-only playlists submitted by users and approved by administrators. Search and sort items inside any community playlist.
* **Favorite Sites** — Press and hold any site card (or **hold OK** on Android TV) to add or remove it from your **Favorites** section.
* **Revisit Recently Opened Sites** — Quickly jump back to sites you opened recently. Press and hold a card in *Recently opened* to remove it, or tap **Clear** to clear the whole section.
* **Search Live** — Filter both community playlists and public sites instantly using the search box.
* **Continue Where You Left Off** — When enabled or available, a banner lets you reopen your last web page, playlist, or IPTV session with its saved settings.
* **See Important Notices**:
  * **Welcome Back** banner after signing in.
  * **Admin Replies** card when an administrator responds to one of your error reports.
  * **Publish Decision** card when your community publish request is approved, rejected, or revoked.
  * **Update Available / Update Ready** banner when a newer app version is published.
  * **Maintenance / Forced Update** screen if the app is temporarily paused for maintenance or requires a mandatory update.

From the Home top bar you can also jump straight to **History**, **Dashboard / Account**, and **Settings**.

---

## 2. Accounts & Personal Dashboard

Tap the **Profile / Person** icon on the Home screen and choose **Continue with Google** to open your personal **Dashboard**.

### What you see on your Dashboard
* **My Playlists** — All personal **URL / Link playlists** and **M3U / IPTV playlists** you created.
* **Shared With Me** — Playlists that friends invited you to join (read-only access).
* **Search & Sort** — Find playlists quickly and sort items by:
  * Name (A–Z)
  * Name (Z–A)
  * Newest First
  * Oldest First
  * URL

### Creating a Playlist
Tap the **+** button to choose between two playlist types:
1. **URL / Link Playlist** — For websites and web streaming links (up to **50 playlists** per user, **100 sites** per playlist).
2. **M3U / IPTV Playlist** — An empty IPTV container where you can add `.m3u` / `.m3u8` URLs, local files, or raw stream text (up to **50 M3U playlists** per user, **200 streams** per playlist).

You can also use the dedicated **Load M3U** flow to immediately import an M3U playlist from a URL or file on your device.

### Account Menu (⋮)
* **History** — Open local browsing and playback history.
* **Settings** — Customize appearance, browsing, privacy, updates, and support.
* **Administrator access** — Opens the Admin Console for admins (or shows your user ID if you are not yet registered as an admin).
* **Sign out** — Signs out after a confirmation prompt.
* **Delete my account** — Permanently deletes your account, all playlists you own (including their invite links), and removes you from shared playlists. Requires typing `DELETE` and confirming your Google account. This cannot be undone.

---

## 3. Managing URL / Link Playlists

When you open a playlist you **own**, you get four tabs:

* **Watch** — The same clean card gallery that invited friends see.
* **Manage** — Full editing controls for every site in the playlist.
* **Invites** — Create and control private share links.
* **Joiners** — View and manage people who joined through your invites.

Friends who join a playlist see a **read-only** gallery where they can open sites, favorite them, sort/search, report an error, or **Leave playlist** from the menu.

### Adding & Editing Sites
When adding or editing a site, you can configure:
* **Title** and **URL** (validated automatically).
* **Icon URL** (optional — if left blank, the site's favicon is used automatically).
* **Category** (groups the site under a heading; pick an existing category chip or type a new one).
* **Visible / Enabled** toggle (hide a site without deleting it).
* **Pop-ups allowed** — Default pop-up preference for this site.
* **Desktop site** — Load the desktop version of the website by default.
* **Restrict to domain** — Keep navigation inside the site's own domain (with optional comma-separated **extra allowed domains**, e.g., CDNs or login domains).

If you leave an unsaved new-site form, StreamHub offers a **Saved Draft Available** option next time you open the editor so you can restore your work.

### Organization & Bulk Tools (Manage tab & ⋮ menu)
* **Reorder Sites** — Drag and drop cards to change their order. On Android TV or with TalkBack accessibility, use the **Move up** / **Move down** buttons or actions.
* **Rename / edit details** — Update the playlist name and description.
* **Check all links** — Tests every site in the playlist and labels each result as **OK**, **Restricted**, or **Failed**.
* **Bulk Replace Domain** — Replace an old domain with a new domain across selected items (includes a filter box plus **Select All** / **Select None**).
* **Export sites (JSON)** — Save a backup of your playlist links to a JSON file.
* **Import sites (JSON)** — Restore or add links from a JSON file. Invalid items are skipped, and duplicates are checked **case-insensitively by URL** so variants with different parameters are preserved for review.
* **Request publish as public** — Submit your playlist for administrator review to be featured under *Community playlists* on the Home screen.
* **Report Error to Admin** — Send a report directly from the playlist menu.
* **Delete playlist** — Permanently deletes the playlist, its sites, and its invite links.

---

## 4. Sharing Playlists with Invite Links

Share any personal URL playlist privately using **invite links** — no need to make it public.

### Creating an Invite Link
From your playlist's **Invites** tab, create up to **10 active invite links** per playlist. For each link, choose:
* **Label** — Optional name to remember who the link is for (e.g., *Family*, *Friends*).
* **Expiry** — **Never**, **24 hours**, **7 days**, or **30 days**.
* **Join limit** — **Unlimited**, **1 person**, **5 people**, **10 people**, or **25 people**.

Each invite card displays its live status:
* **Active** — Ready to accept new joiners.
* **Paused** — Temporarily turned off; can be resumed anytime.
* **Full** — Reached its maximum total joins.
* **Expired** — Passed its expiry time.
* **Revoked** — Permanently turned off.

Revoked and expired links automatically collapse under **Show revoked & expired**.

### Managing Access
* **Copy / Share** — Send the invite link via any app or copy it to your clipboard. Verified invite links open directly inside StreamHub when installed.
* **Pause / Resume** — Temporarily freeze or re-enable a link without affecting current joiners.
* **Revoke** — Permanently disables a link so nobody new can join. When revoking, you can optionally check the box to **also remove everyone who joined using that link**.
* **View Joiners** — Filter the **Joiners** tab to see everyone who joined through a specific link.

### Joiners Tab & Privacy
* Owners see each joiner's **display name**, **profile photo**, **which link they used**, and **when they joined**.
* **Email addresses are never shared** with playlist owners or other members.
* **Removing a joiner** (or when a member leaves on their own) revokes their access and permanently consumes their slot on that link — they cannot rejoin with the **same** link. Send them a new invite link if you want to invite them back.

### Joining a Friend's Playlist
1. Open the invite link sent to you.
2. Sign in with Google (required for private playlists).
3. Review the playlist name, owner name, and privacy notice.
4. Tap **Join playlist** — it now appears under **Shared With Me**.

If a link is paused, expired, full, or revoked, the screen lets you know so you can ask the owner for a fresh link.

---

## 5. M3U / IPTV Playlists & Player

StreamHub includes full support for IPTV playlists and live streams (`.m3u` / `.m3u8`).

### Loading & Managing Streams
* **Load from URL** — Paste an `.m3u` or `.m3u8` URL.
* **Load from Device** — Pick an `.m3u` or `.m3u8` file from your device storage.
* **Create Empty Container** — Create an M3U playlist from the Dashboard first, then tap **Add Links** to paste an M3U/M3U8 URL, raw M3U text, or a single stream link.
* Inside an M3U playlist you can:
  * **Edit details** (name and description).
  * **Edit or delete** individual channels/streams.
  * **Play in IPTV Player** — Launches the built-in player.
  * **Request publish as public** — Submit the M3U playlist for community featuring (admins can publish directly).
  * **Report Error to Admin** — Report issues with the playlist.
  * **Delete playlist** — Remove the M3U playlist.

### Built-in IPTV Player
* Plays **HLS**, **DASH**, and standard progressive streams using saved request headers when launched from the browser.
* **Automatic recovery & retry** — Automatically retries transient playback failures and recovers when a live stream falls behind its live window.
* **Auto-advance** — Moves to the next enabled stream when the current item ends.
* **Language / Audio Track Selector** — Tap the **Language (globe)** icon in the player toolbar to choose available audio tracks or languages using a TV-friendly dialog.
* **Report Error to Admin** — Tap the **Bug** icon in the toolbar (or on the error card) to send stream details directly to administrators.

---

## 6. Built-in Web Browser & Playback Tools

Tapping any site opens StreamHub's built-in browser, tuned for web video playback and privacy.

### Browser Menu Actions
Tap **⋮** on phones/tablets — or press the **MENU** key / **long-press BACK** on Android TV — to access:

| Action | Description |
|---|---|
| **Back to App** | Instantly return to StreamHub (also shown as a floating button on Android TV). |
| **Fix Errors 232632 & 232404** | Runs automatic recovery for common web video decoding/buffering errors. |
| **Report Error to Admin** | Sends the current URL, active compatibility switches, and recent errors to admins. |
| **Save to my playlist** | Bookmarks the current page into one of your personal playlists. |
| **Add to public list** | *(Admins only)* Saves the current page straight into the global public list. |
| **Picture-in-picture** | *(Phones/tablets)* Shrinks playback into a floating mini-window. |
| **Sleep timer** | Automatically stops and closes playback after a chosen countdown. |
| **Remote cursor** | *(Android TV only)* Switch between on-screen pointer mode and D-pad link focus mode. |
| **Reload** | Reloads the current page. |
| **Clear site data & reload** | Clears cookies, cache, form data, and browser history for a fresh reload. |
| **Add / Remove favorite** | Toggles the site in your Home Favorites. |
| **Bookmark / Remove bookmark** | Bookmarks the exact current page URL. |
| **Ad blocker mode** | Cycles between **Off**, **Smart bypass**, and **Strict** for the current site only. |
| **Network diagnostics** | Shows blocked domains, failed loads, page inspection, and playback compatibility switches. |
| **Desktop site** | Toggles between mobile and desktop versions of the site. |
| **Larger / Smaller text** | Adjusts text zoom percentage. |
| **Fullscreen** | Hides the top bar and system bars for distraction-free viewing. |
| **Orientation lock** | *(Phones/tablets)* Locks or unlocks screen rotation. |
| **Open with IPTV Player** | Extracts the active video/stream URL (including `.m3u8` manifests) and plays it in StreamHub's IPTV Player with the page's headers. |
| **Open with external player** | Sends the detected video stream to another installed video player app. |
| **Open in browser** | *(Phones/tablets)* Opens the current HTTPS URL in your default web browser. |

### Ad Blocker Modes
Choose a global default in **Settings**, or override it for individual websites from the browser menu:
* **Off** — Allows all ads and avoids triggering ad-blocker detection.
* **Smart bypass** *(default)* — Blocks known ad networks using harmless `200 OK` stubs so sites are less likely to detect an ad blocker.
* **Strict** — Blocks known ad networks with `HTTP 403`. Strongest blocking, though some sites may detect it.

### Network Diagnostics & Error 232632 / 232404 Auto-Fix
Open **Network diagnostics** from the browser menu to inspect blocked hosts and failed requests, copy the report, temporarily **Allow blocked & reload**, or toggle playback compatibility switches (each reloads the page):
1. **X-Requested-With header** — Remove the header if a video host rejects embedded WebView requests.
2. **iframe `blob:` / `data:` pages** — Allow embedded player frames when needed.
3. **DRM permission** — Grant DRM permission if required by a player.
4. **App's fake ad-flags script** — Toggle the anti-adblock helper script.
5. **Prefer H.264 video** — Useful for smoother hardware playback on Android TV and older devices.

### Built-in Safety & Pop-up Protection
* Pop-ups **only open after a user tap** (automatic script pop-ups are always blocked) and are checked against the ad blocker and domain lock before opening inside the app.
* `http://` links are upgraded to `https://` where supported; non-web schemes are blocked.
* Local file access and unsolicited camera, microphone, and location permission prompts are blocked; Safe Browsing is enabled.

---

## 7. Browsing History & Session Resume

StreamHub keeps a **local, on-device history** (never uploaded to the cloud) of:
* Web pages opened in the built-in browser (including saved browser settings summary).
* URL playlists and M3U playlists you visited.
* IPTV player sessions.

From the **History** screen you can:
* Tap any entry to **resume** right where you left off.
* Delete individual entries with the trash icon.
* Tap **Clear** to erase all local history and remembered per-site browser settings.

Toggle **Auto-resume last screen on launch** in **Settings** if you want StreamHub to automatically reopen your most recent screen on startup.

---

## 8. Settings, Updates & Support

Open **Settings** from the Home screen or Dashboard menu.

### Appearance
* **Theme** — Choose **System**, **Light**, or **Dark**.
* **Page Transition Animation** — Choose **Slide**, **Fade**, **Scale**, or **None**.

### Browsing
* **Pop-up windows** — **Per site**, **Always block**, or **Always allow**.
* **Ad blocker** — Choose **Off**, **Smart bypass**, or **Strict**, and reset any per-site overrides in one tap.
* **Keep screen on** — Prevents the screen from dimming while watching.
* **Auto-resume last screen on launch** — Automatically reopens your last playlist, M3U list, or web page.
* **View browsing history** — Shortcut to the History screen.
* **Remote cursor** *(Android TV only)* — Toggle between the on-screen pointer and D-pad focus jumping.

### Privacy
* **Send crash reports** — Opt in or out of anonymous crash diagnostics (no browsing history included).
* **Clear browsing data** — Deletes cookies, site storage, cached files, and local browsing history (signs you out of websites inside the browser).

### App Updates
* View your **installed version** and the **latest published version**.
* **Force Reinstall App** — Downloads the published APK directly into private in-app storage with live progress and launches the Android system package installer — no external browser or storage permission needed. Supports newer, same-version, or lower version codes and cleans up the downloaded file automatically afterward.
  * *Note:* Android blocks installing a lower version code over a higher one; uninstall first if rolling back to an older version. On first use, you may be prompted to allow StreamHub to install unknown apps.

### Support & Information
* **My Reports** — View all bug reports and feedback you have sent, along with admin replies and status updates. Shows a **new reply badge** when an admin responds.
* **Report error / feedback to admin** — Send feedback or report a problem directly from Settings.
* **Help & Full Manual** — Built-in quick reference inside the app (shows an extra *Admin Manual* tab for administrators).
* **View Version Changelog & What's New** — Browse highlights and fixes for each release.
* **Share StreamHub App** — Share the live download link (or hosted web app link) with friends.

### Legal & Privacy
* Open the **Privacy Policy & Statement** dialog to review how account details, local browsing data, and crash reports are handled.

---

## 9. Using StreamHub on Android TV

StreamHub is designed for big screens and D-pad remotes:

* **Focus & Navigation** — The first card auto-focuses when screens load. Focused cards highlight and scale clearly so you always know where you are.
* **Browser Controls** — Press the **MENU** button on your remote or **long-press BACK** inside a site to open browser actions. A persistent **Back to App** option makes returning easy.
* **Remote Cursor Mode** — Move an on-screen pointer with the arrow keys and click with **OK** for websites that aren't built for remotes. Toggle it off in Settings or the browser menu to jump directly between links instead.
* **Reordering Lists** — Use the explicit **Move up** / **Move down** buttons instead of touch drag-and-drop.
* **Tips for Smooth TV Playback**:
  * Enable **Prefer H.264 video** in *Network diagnostics* if a stream stutters.
  * Use the **Language / Audio Track** icon in the IPTV Player toolbar to switch audio languages cleanly with the D-pad.
  * Adding and organizing large playlists is fastest on a phone or web browser — changes sync to your TV automatically.

---

## 10. Web App Differences & Limitations

StreamHub also runs in web browsers (including iPhone, desktop, Android browsers, and smart TV browsers) and can be installed as a web app. The web version includes its own **Appearance Studio** under Settings with **Aurora**, **Cosmic Violet**, **Solar Ember**, and **Daylight** color palettes plus Dark / Light / System display modes (saved locally in your browser).

Because web browsers enforce strict security rules on third-party websites, a few features behave differently compared to the Android app:

| Feature | Android App | Web Browser |
|---|---|---|
| Public list, search, playlists, sorting | Full support | Full support |
| Appearance themes | System / Light / Dark + Page transitions | Appearance Studio (4 palettes + display modes) |
| Ad blocker inside third-party sites | Off / Smart bypass / Strict + per-site overrides | Not possible (browsers block cross-site inspection) |
| Desktop mode, domain lock & text zoom inside sites | Full support | Not possible inside cross-origin frames |
| Sites that block embedding | Works in built-in browser | Shows an **Open in new tab** option |
| `http://` streams & custom request headers | Supported | Blocked by HTTPS browsers / browser controls headers |
| HLS / DASH IPTV playback | Built-in native player | Depends on whether the stream provider allows browser playback (CORS) |
| Force Reinstall App (APK) | Direct in-app download & install | Download link & web refresh prompt |
| Background notifications | Supported | Not available in web browsers |

---

## 11. Who can do what (enforced by `firebase/database.rules.json`, 106 automated checks)

| Action | Anonymous | Any signed-in user | Member | Owner | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Read public list / appConfig | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit public list / appConfig | ❌ | ❌ | ❌ | ❌ | ✅ |
| Create a playlist | ❌ | ✅ (own) | ✅ | ✅ | ✅ |
| Read playlist + sites | ❌ | ❌ | ✅ | ✅ | ❌ (not special) |
| Edit / delete playlist, add sites | ❌ | ❌ | ❌ | ✅ | ❌ |
| Create / pause / revoke invites | ❌ | ❌ | ❌ | ✅ | ❌ |
| Read **one** invite (needs token) | ❌ | ✅ | ✅ | ✅ | ✅ |
| **List** invites | ❌ | ❌ | ❌ | own only (query rule) | ❌ |
| See joiners | ❌ | ❌ | ❌ (own record only) | ✅ | ❌ |
| Remove a joiner | ❌ | ❌ | self (leave) | ✅ | ❌ |

---

# Part 2: Administrator Guide

## 12. Accessing the Admin Console

To open the **Admin Console**:
1. Open your **Dashboard** (from the Profile icon on the Home screen) and sign in with an authorized administrator Google account.
2. Open the **⋮** menu and select **Manage public list** (or **Administrator access**).

If a signed-in account does **not** have administrator privileges, the screen shows a message indicating the account is not registered as an administrator (along with your user ID on the access prompt so an owner can authorize it).

The Admin Console is organized into four tabs:
1. **Public List** — Manage global streaming sites visible to everyone.
2. **Users** — Monitor registered accounts.
3. **Requests** — Review community playlist publish requests.
4. **Reports** — Read, filter, reply to, and resolve user error reports.

Tap the **Warning / Alert** icon in the top bar anytime to open **App Updates & Maintenance**.

---

## 13. Real-Time Alerts & Dashboard Notifications

Administrators see live notification cards automatically on the Home screen and inside the Admin Console:
* **New Users Joined** — Alerts you when new users register (up to 5 names shown in preview). Tap the card to **mark as seen**.
* **New / Unresolved Error Reports** — Banner showing how many reports need attention; tap to jump straight to the **Reports** tab.
* **Pending Publish Requests** — Banner showing how many community playlists are waiting for review; tap to jump straight to the **Requests** tab.

Non-admin users never see these cards.

---

## 14. Managing the Public List

The **Public List** tab controls the default catalog shown to every StreamHub user without login.

* **Add Link** — Tap the floating **Add Link** button to add a site with title, URL, optional icon (or auto-favicon), category, visibility (show/hide), pop-up policy, desktop mode, and domain lock (+ extra allowed domains).
* **Edit / Hide / Delete** — Edit existing entries, toggle visibility to hide a site from users without deleting it, or remove it permanently.
* **Reorder** — Drag and drop cards to set the display order, or use **Move up** / **Move down** buttons (on TV or accessibility).
* **Copy to Playlist** — Duplicate a public site directly into one of your personal playlists.
* **Check All Links** — Verify health across every public stream in one tap (**OK**, **Restricted**, or **Failed**).
* **Export Public List** *(⋮ menu)* — Save all public links as a JSON backup (`streamhub-public-list.json`).
* **Import Public List** *(⋮ menu)* — Import links from a JSON file (invalid entries and duplicate URLs are skipped cleanly).
* **Bulk Replace Domain** *(⋮ menu)* — Swap an outdated domain across multiple selected public links at once (with search filter and Select All / Select None).

---

## 15. Monitoring Users

The **Users** tab displays a list of registered users with the total count shown in the tab label. For each user, you can see:
* Profile photo & display name
* Email address
* Relative **last active** timestamp

---

## 16. Reviewing Community Publish Requests

When users submit a personal URL or M3U playlist via **Request publish as public**, it appears in the **Requests** tab (with pending count in the tab label).

### Finding Requests
* **Search** by playlist name, owner name, or description.
* **Filter chips**: **All**, **Pending**, **Approved**, **Rejected**, **Revoked**.

### Actions per Request
* **Accept** — Approves the request and publishes a public copy to *Community playlists* on the Home screen.
* **Reject** — Declines the request; the requester receives a decision alert card on their Home screen.
* **Update public copy** *(for Approved requests)* — Refreshes the published public copy with the owner's latest playlist contents.
* **Revoke** *(for Approved requests)* — Removes the playlist from *Community playlists* and updates the request status; the owner is notified.
* **Delete** — Permanently removes the request record.

---

## 17. Handling Error Reports & Replies

User bug reports, feedback, and automatic crash reports appear in the **Reports** tab (with the unresolved count shown in the tab label).

### Finding Reports
* **Search** by email, URL, or error details.
* **Filter chips**: **All**, **Active**, **Replied**, **Fixed**, **Crashes**.

### Actions per Report
* **Copy** — Copies user, URL, device info, error details, and any reply to the clipboard.
* **Share** — Shares the formatted report via another app.
* **Reply** — Opens a dialog to write a fix or explanation back to the user (up to 2,000 characters), with a **Mark as fixed** checkbox. Users see your reply inside **Settings → My Reports** and get an **Admin Replies** alert card on the Home screen.
* **Delete** — Permanently deletes the report (after confirmation).

---

## 18. App Updates & Maintenance Mode

Open **App Updates & Maintenance** from the Admin Console top bar to control updates and availability remotely for all users:

| Setting | Effect |
|---|---|
| **Latest Version Code** | Triggers a dismissible **Update available** banner on devices running an older version. |
| **Latest Version Name** | Human-readable version label shown in the update banner and Settings (e.g., `v8.0.0`). |
| **Minimum Supported Version Code** | Blocks older app versions with a **forced update** screen until they update. Leave empty for no forced update. |
| **Update APK / Store URL** | HTTPS link used by in-app updates, **Force Reinstall App**, **Share StreamHub App**, and web app download/share buttons. |
| **Release Notes ("What's new")** | Short message (up to 500 characters) displayed to users in the update banner. |
| **Maintenance Mode (Kill Switch)** | Displays a *temporarily unavailable* screen to all regular users. Administrators can still access the Admin Console to turn it back off. |
| **Maintenance Message** | Custom message shown to users while maintenance mode is active (up to 200 characters). |

Tap **Publish** / **Publish Settings** to apply changes immediately to all connected devices.

---

## 19. Admin Shortcuts Across the App

In addition to the Admin Console, administrators get quick publishing actions elsewhere in StreamHub:

* **Browser menu** → **Add to public list**: Bookmark the page you are currently viewing straight into the global public catalog.
* **Playlist Detail (Manage tab)** → **Copy to Public**: Copy a single site from a personal playlist to the public list.
* **Playlist Detail (⋮ menu)** → **Copy all playlist links to Public list**: Copy every link in a personal playlist into the public list in one action.
* **M3U Playlist (⋮ menu)** → **Publish as public**: Publish an M3U playlist directly without going through the request approval queue.
