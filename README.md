# Scaena

Scaena (pronounced SEE-nuh) is a modern Swift app for iOS and iPadOS. Track your favorite TV Shows, Movies, and Anime and explore new ones.

> **Platform Note:** Scaena is designed and optimized specifically for iPhone and iPad. While iPad apps can run on Apple Silicon Macs, Scaena is not officially supported or optimized for macOS and does not work well on desktop environments. For the intended experience, please use Scaena on iOS or iPadOS.

---

## Key Features

### 🔌 Seamless Simkl Integration & AUTH V2 (Pro)
Scaena connects directly with your Simkl account using modern Simkl AUTH V2 (OAuth with PKCE) to automatically import and synchronize your entire watch history, watchlist progress, ratings, personal memos (**My Memo**), editable watched/added-on dates (including unknown watch dates), and anime title language preference (English, Romaji, or Native). Linking your Simkl account enables real-time synchronization so your progress updates are preserved across all your devices and services.
> **Note:** Simkl plans to deprecate legacy AUTH V1 around April 2027. Scaena supports seamless in-app migration to AUTH V2 via Settings → Simkl Account.

### 🔁 Rewatch Tracking (Pro)
Track multiple rewatches for your favorite TV shows, movies, and anime without losing or overwriting your original watch history. Scaena Pro manages isolated rewatch sessions locally via iCloud (no Simkl subscription required) or syncs seamlessly with Simkl Pro & VIP accounts, with automatic migration if you upgrade or connect later.

### 📊 Watch Stats & Insights (Free & Pro)
Gain deep clarity into your watching habits and entertainment library:
- **Free**: Inspect total episodes watched, movies completed, TV/movie/anime media proportions, your glanceable summary metrics card right on the Home tab, and a shareable **Overview** PNG stats card.
- **Pro**: Unlock comprehensive analytics including a 365-day watch activity heatmap, viewing streaks, library health and backlog audits, weekday rhythm charts, rating distribution histograms, decade and era timelines, top TV network breakdowns, Hall of Fame podiums, Simkl minute-by-minute lifetime watch time with unreleased backlog calculations, and shareable PNG cards for every Pro insight.

### 📈 Ratings Arc (Free & Pro)
Visualize episode quality across every season of a TV show or anime right from its detail page:
- **Free**: View a glanceable season-by-season episode rating trend card with series average, peak, and low highlights.
- **Pro**: Unlock the full episode-by-episode ratings breakdown with season range charts, expandable episode lists, and watched episode indicators.

### 📑 Custom Lists & Franchises (Free & Simkl Beta)
Organize your cinema and television experience your way with Custom Lists and Franchise collections:
- **Scaena Custom Lists (Free)**: Create, curate, and reorder personal custom lists for any theme, marathon, or mood with seamless iCloud synchronization across your Apple devices.
- **Franchises & Open on Simkl (Free)**: Browse related franchise collections directly on TV show, movie, and anime detail pages, tap any franchise to explore its full list inside Scaena, and jump directly to Simkl custom lists or franchise lists on the web via **Open on Simkl** to like or follow them.
- **Simkl Custom Lists (Beta, Pro)**: Full 2-way Simkl custom list sync—create, edit, delete, favorite, reorder (`user_position`), add private notes and tags, manage collaborators, and convert local iCloud lists to Simkl (requires Scaena Pro and an active Simkl Pro or VIP subscription).

### 📸 List Snapshots & Web Sharing (Free)
Share your curated cinema, television, and anime collections with anyone as standalone, responsive web pages:
- **One-Tap Web Links**: Export full watchlists (Aired/Released, Upcoming, or All), default status lists (Watching, Plan to Watch, Completed, etc.), or personal custom lists to interactive web links (`caldwellappsco.com/list/...`).
- **Interactive Web Viewer & App Import**: Friends and followers can view your lists in any mobile or desktop browser, search and filter items, or tap **Open in Scaena** to import titles directly into their own watchlist or custom lists.
- **Immutable Snapshots**: Whenever a list is shared, Scaena records an immutable snapshot saved under **Settings → List Snapshots**, preserving the list title, category, item counts, artwork previews, and full payload.
- **CloudKit Instant Revocation**: Revoke any published link with a single tap. Scaena flags the snapshot in Apple's CloudKit Public Database, instantly blocking web viewers from accessing the content. You can un-revoke at any time to restore access.
- **Recently Deleted Retention**: Soft-delete snapshots with a 30-day trash retention window before permanent removal.

### 📦 Import, Export & Backup (Free)
Move or back up your entire library anytime under **Settings → Data & Backup**:
- **Full JSON & CSV Exports**: Export complete JSON backups (watchlist, watched episodes, rewatch sessions, custom lists, and settings) or Summary & Detailed CSV spreadsheets with standard IMDb, TMDB, TVDB, and Simkl IDs.
- **Multi-Tracker Import**: Import directly from **Scaena**, **Simkl**, **Trakt**, **Letterboxd**, **IMDb**, **MDBList**, **WeTrakr**, **Serializd**, and **Generic CSV** with auto-detection, resumable background progress, Import History, and a manual resolver for unmatched titles.
- **Pre-Restore Safety Snapshots**: Automatic pre-restore safety snapshots with one-tap rollback protect your library before any restore or bulk import.
- **Simkl Batch Upload (Pro)**: Connected Scaena Pro + Simkl accounts can automatically upload imported third-party libraries to Simkl in 50-item batches.

### 📺 Smart Watchlist Tracking & Home Premieres
Organize all your television series, movies, and anime in unified lists. Track **Aired Remaining** episode counts and **Watchlist Time Remaining** estimates (backed by Simkl and TVDB episode runtimes), follow upcoming and freshly debuted releases in the **Premieres** Home module, inspect per-episode IMDb ratings and Simkl community user stats on title detail pages, exclude titles from chosen custom lists, group by network with collapsible sections and custom Network Order (Most Shows, Most Episodes, Name A–Z), rate your favorite media, and manage what to watch next.

### 🧭 Explore & Discover Trending
Find new favorites instantly. Browse live lists of trending TV shows and movies directly from Simkl, filterable by Today, This Week, This Month, In Theaters, and Certification.

### 💡 Recommendations & Discovery (Free & Pro)
Discover what to watch next tailored to your taste:
- **Free**: View global community recommendations and top-rated titles for any show, movie, or anime.
- **Pro**: Connect your Simkl account (requires Simkl Pro/VIP subscription) to unlock personalized recommendations tailored specifically to your watch history and taste profile.

### 📅 Release & Airing Calendars
Never miss an episode release again. Scaena features an interactive calendar detailing upcoming release dates and exact air times for your tracked shows and movies, plus a 12-month **Past Calendar** archive—all customized to your local timezone.

### 🔔 Flexible Push Notifications (Free & Pro)
Never miss an episode release again:
- **Free**: Choose between **Fixed Time** (set fixed daily notification times) or **Exact Air Date & Time** for TV Shows, Movies, and Anime categories in central settings.
- **Pro**: Set **Custom Notifications** directly on any show, movie, or anime sheet with custom day offsets (-7 to +3 days) and specific alert times overriding central defaults.

### 🛡️ Native Spoiler Protection
Protect yourself from plot details before you watch, with separate toggles for TV Shows and Anime. Included for all users on both Free and Pro tiers. When enabled, Scaena:
- Replaces episode-specific thumbnails with season cover art.
- Completely hides unwatched episode synopses behind an interactive tap-to-reveal banner until you mark the episode as watched or complete the show.
- Hides Low and Peak episode numbers on Ratings Arc cards and season breakdowns.

### 🎨 Custom Layouts and Theming (Pro)
Tailor Scaena to match your personal style. Scaena Pro unlocks premium visual themes (Dark Grey, Dark Blue, Arctic Night, Dark Cocoa, and Plum alongside Free System, Charcoal Green, Light, and Dark themes), custom background, card, and accent color pickers with live WCAG contrast guardrails, and Pro watchlist layouts (**Compact Cards**, **Glass Cards**, **Glass Compact Cards**, **Poster Grid**, and **Minimal List**, alongside Free **Standard Cards**).

### 📱 Home Screen Widgets (Pro) & iOS 18 Controls (Free)
Keep your watchlist progress and airing schedules right on your home screen. Scaena Pro supports customizable Home Screen widgets in Small, Medium, and Large sizes, alongside free iOS 18 Control Center & Lock Screen quick-launch buttons:
- **Watchlist (Pro)**: Track next episode details and release statuses.
- **Calendar (Pro)**: View daily airing schedules and release times.
- **Custom Lists (Pro)**: Display items from your custom categories (e.g. Plan to Watch, On Hold).
- **Controls (Free)**: Launch directly into your Watchlist, Calendar, or Explore tabs via Lock Screen and Control Center buttons.
All widgets support premium glassmorphic styling and auto-refresh in real-time.

### 🔄 Multi-Device iCloud Sync
Your watchlist and personal preferences are backed up automatically and synced securely across all your personal iOS and iPadOS devices using Apple iCloud.

### 🌍 Multi-Language Localization
Scaena is fully localized into 22 global languages: English, Spanish, Chinese (Simplified & Traditional), Japanese, French, German, Portuguese (Portugal & Brazil), Italian, Korean, Russian, Arabic, Dutch, Swedish, Norwegian, Danish, Hindi, Turkish, Indonesian, Vietnamese, and Polish. Setting your language in settings automatically localizes the user interface and retrieves corresponding media metadata.

---

## ✦ Scaena Pro Features

Unlock the full power of Scaena with **Scaena Pro**:

1. **Unlimited Watchlist Items**: Expand beyond the 20-item free tier limit to track your entire media library without restrictions.
2. **Watch Stats & Insights**: Unlock 365-day activity heatmaps, viewing streaks, library health audits, weekday rhythms, rating distributions, decades, top networks, Hall of Fame, and Simkl watch-time metrics.
3. **Custom Notifications**: Set per-title alert times and custom day offsets (-7 to +3 days) for TV shows, movies, and anime.
4. **Automatic Simkl Synchronization & Custom Lists**: Instant, continuous synchronization of watch history, ratings, personal memos, editable dates, rewatch progress, batch upload for third-party imports, and 2-way Simkl custom lists (Beta, requires Simkl Pro/VIP) across all devices.
5. **Rewatch Tracking (iCloud & Simkl PRO/VIP)**: Track multiple isolated rewatch sessions per title locally via iCloud or synced with Simkl Pro & VIP without losing or overwriting your original watch history.
6. **Home Screen Widgets**: Access your Watchlist, Calendar, and Custom Lists directly from your iOS and iPadOS Home Screen.
7. **Custom Themes, Backgrounds & Accent Colors**: Unlock 5 premium color schemes (Dark Grey, Dark Blue, Arctic Night, Dark Cocoa, Plum) plus custom background, card, and accent color pickers with WCAG contrast guardrails.
8. **Custom App Icons**: Personalize your Home Screen with 11 custom app icons (Light, Dark, Blackout, Neon, Red Blue, Green Purple, and Vaporwave), alongside the default System icon.
9. **Ratings Arc Full Breakdown**: Dive into full episode-by-episode ratings breakdowns with season range charts and watched episode indicators on TV show and anime detail pages.
10. **Customizable Detail Page Sections**: Toggle optional sections on or off and drag to reorder how sections appear on TV show, movie, and anime detail pages.
11. **Pro Watchlist Layouts**: Switch between **Compact Cards**, **Glass Cards**, **Glass Compact Cards**, **Poster Grid**, and **Minimal List** alongside Free Standard Cards.

---

## Getting Started

1. **Download & Install**: Launch Scaena on your iPhone or iPad.
2. **Connect Simkl**: Log in with your Simkl account in Settings to sync and load your watched history, movies, and TV shows.
3. **Track & Customize**: Browse your watchlist, view upcoming episode calendars, or configure native spoiler warnings and themes.

---

## Privacy First

We believe your watch history belongs to you. Scaena operates under a strict privacy-first model:
- **No Tracking**: We do not run any remote user tracking, profiling, or custom analytics servers.
- **Secure Storage**: Your credentials and settings are stored locally on your device or synced via your own secure iCloud container.

---

## Support & Feedback

We'd love to hear from you! If you have any questions, encounter a bug, or want to suggest a new feature:
- **GitHub Issues**: [caldwellapps/scaena-app/issues](https://github.com/caldwellapps/scaena-app/issues)
- **Reddit Community**: [r/ScaenaApp](https://www.reddit.com/r/ScaenaApp/)
- **Bluesky**: [@scaenaapp.bsky.social](https://bsky.app/profile/scaenaapp.bsky.social)
- **Email us**: [hello@caldwellappsco.com](mailto:hello@caldwellappsco.com)
- **Visit the Help Desk**: [CaldwellApps Support & Documentation](https://caldwellappsco.com)
