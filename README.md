# ExpenseEye Releases

Public signed APK downloads and release notes for **ExpenseEye** (offline-first personal & household expense tracker for Android).

> 📥 **Latest Release:** [**v1.7.4**](https://github.com/ShyamCreation/ExpenseEye-releases/releases/tag/v1.7.4) (`Android 11+ / minSdk 30`)  
> 📋 **All Releases:** [View all releases & changelogs](https://github.com/ShyamCreation/ExpenseEye-releases/releases)

---

## Which APK Should I Download?

Each release provides ABI-specific signed APKs for smaller download sizes:

| APK File | Size | Best For |
| --- | --- | --- |
| [`expenseeye-v1.7.4-arm64-v8a-release.apk`](https://github.com/ShyamCreation/ExpenseEye-releases/releases/download/v1.7.4/expenseeye-v1.7.4-arm64-v8a-release.apk) | 13.78 MB | Most modern Android phones & tablets (recommended) |
| [`expenseeye-v1.7.4-armeabi-v7a-release.apk`](https://github.com/ShyamCreation/ExpenseEye-releases/releases/download/v1.7.4/expenseeye-v1.7.4-armeabi-v7a-release.apk) | 12.77 MB | Older 32-bit ARM Android devices |
| [`expenseeye-v1.7.4-x86_64-release.apk`](https://github.com/ShyamCreation/ExpenseEye-releases/releases/download/v1.7.4/expenseeye-v1.7.4-x86_64-release.apk) | 13.91 MB | x86_64 Android emulators / ChromeOS |

---

## What's New in v1.7.4

- **Floating Tab Bar & Smooth Morph:** Navigation now floats in a sleek pill bar with a smooth sliding indicator that morphs uniformly into a circle when scrolling down across all five tabs (**Home**, **History**, **Analytics**, **Savings**, **Hub**).
- **Subtle Scroll-Time Transparency:** The floating `+` button, collapsed circular tab, and scroll-to-top (`^`) button gently fade while scrolling so underlying content stays readable, then return smoothly when you stop.
- **Press-and-Hold Peek for Hidden Amounts:** When **Hide Amounts** is active, press and hold the `+` button on **Home**, **History**, or **Lending & Borrowing**—or the collapsed circle on other tabs—to briefly peek at real amounts; release to hide them again immediately without opening anything accidentally.
- **Smarter Hub Settings Search:** Tapping any search result jumps straight to the exact setting, scrolls it into view, and gently highlights it until you tap or scroll—pressing Back keeps your search query and scroll position intact.
- **Clearer Template Schedule Wording:** Removed alarm-only wording from **1-Tap Template** schedule labels for clearer auto-log setup.

---

## What's New in v1.7.3

- **Hide Amounts Privacy Mode:** Tap the single eye icon on **Home** to mask monetary amounts with lowercase `x` digits on **Home Only** or **Everywhere**—saved automatically with zero flash on launch.
- **Cleaner History & Card Filter:** Removed the extra clock icon from the **History** header and added a **Card Used** filter in **Transaction History Filters**.
- **Used Apps Rename:** Renamed **Payment Apps** to **Used Apps** across Master Lists and template forms for clearer wording.
- **1-Tap Template Auto-Log & Blank Notes:** Schedule recurring Daily, Weekly, or Monthly auto-logging on fixed-amount templates with a shared schedule picker, two-option turn-off dialog (skip next vs. stop forever), and blank notes preserved when no note is entered.
- **"Add more" Capsule in Log Transaction:** Added an **"Add more"** chip at the end of **Category**, **Used App**, **Source Account**, **Card Used**, and **Event** selectors that jumps to Master Lists and auto-selects the newly created item on return.

---

## What's New in v1.7.2

- **Optional Google Drive Encrypted Backups:** Connect your own Google Drive account to store password-protected AES-256 ZIP backups in an **"ExpenseEye Backups"** folder with daily morning automatic backups (retaining only the latest auto-backup) and in-app download & restore.
- **Analytics Top Account & Card + Collapsible Categories:** Added a filter-aware **Most Used Account & Card** card, collapsed **All Categories** into a dropdown card, and added clear period labels across applicable Analytics cards.
- **Update Dialog & Post-Update "What's New" Sheet:** Displays the latest version and up to 3 changelog highlights with a red `i` indicator in **Hub > About & App Info** until updated, plus a one-time post-update **What's New** sheet on launch.

---

## What's New in v1.7.1

- **Smooth Uninstall & Reinstall Recovery:** Prevents startup loading issues after reinstalling and helps recover your latest backups automatically or unlock them with your backup password.
- **Instant Transaction Saving:** Saving, editing, deleting, and batch-logging transactions now complete immediately without delays.
- **Savings Pinning & Entry Controls:** Pin up to **3** favorite Savings goals at the top, delete individual deposit or withdrawal entries with automatic balance recalculation, and confirm before deleting goals or entries.
- **Safer Confirmations Across the App:** Added confirmation prompts before deleting **1-Tap Templates**, **Reminders**, **Local Backup Snapshots**, or resetting a **Custom Backup Folder**.
- **Secure Notes Vault Safeguards:** Accidental swipe-downs with unsaved edits now prompt **Save** or **Discard**, and editing an existing note places your cursor at the end of the text.
- **Region-Aware Numbers & Calculator Fix:** Automatically formats numbers live while typing and in displays based on your device region (Indian `12,34,567.89`, Western `1,234,567.89`, European `1.234.567,89`), prevents Calculator 10-digit overflow errors, and keeps large 10-digit amounts cleanly on a single line.
- **Cleaner Hub, Savings & Feature Discovery:** Streamlined **Notifications & Alarms**, reorganized **Backups, ZIP & Recovery** into 3 clear cards, cleaned up **Update & Share**, **Savings**, and **Words Suggestion**, and added contextual in-app Feature Discovery tips.

---

## What's New in v1.7.0

- **Savings Tab & Infinite Savings:** Track personal savings goals with deposits, withdrawals, target amounts, optional deadlines, clean progress bars, and an optional no-limit **Infinite Savings** wallet (toggleable in **Hub & Settings > Cycle & Preferences**).
- **Smarter Reports & Analytics:** Added the **Net Saving** comparison chart (Budget vs. Income), a 12-month **This Year** (`YYYY`) view, stricter timeframe filtering (*This Week*, *This Month*, *Last Month*, *This Year*), and full date & time in category drill-down lists.
- **Transaction History & Event Filtering:** Grouped same-date transactions into clean unified cards, added **Event** filtering (including **No Event**), and kept the `+` Log Transaction button focused on **Home** and **History**.
- **Log Transaction Pin/Unpin & 1-Tap Template Events:** Long-press pills in **Log Transaction** to pin/unpin default selections, and attach **Events** directly to **1-Tap Templates** (auto-shown whenever events are enabled in **Master Lists Editor > Events**).
- **Lending & Reminders Improvements:** Linked loans, added money, and repayments sync separately to **History**; **Bills & Reminders** and **Exact Alarms** verify system notification permissions and include protected **10:00 AM** and **2:00 PM** daily reminders sorted by time.
- **Password-Protected ZIP Backups & Privacy Controls:** Export or share JSON backups and CSVs inside password-protected ZIP archives, toggle **Database & Backup Encryption** ON/OFF, and use **System Default** language across **6 languages** (English, Hindi, Bengali, Gujarati, Marathi, Tamil).
- **Hub & Settings Redesign & Update Banner:** Clean standalone category cards with instant search, renamed **Cycle & Preferences** and **Update & Share** sub-screens, and a quick **Download** button in the update banner.
