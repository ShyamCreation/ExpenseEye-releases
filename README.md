# ExpenseEye Releases

Public signed APK downloads and release notes for **ExpenseEye** (offline-first personal & household expense tracker for Android).

> 📥 **Latest Release:** [**v1.7.1**](https://github.com/ShyamCreation/ExpenseEye-releases/releases/tag/v1.7.1) (`Android 11+ / minSdk 30`)  
> 📋 **All Releases:** [View all releases & changelogs](https://github.com/ShyamCreation/ExpenseEye-releases/releases)

---

## Which APK Should I Download?

Each release provides ABI-specific signed APKs for smaller download sizes:

| APK File | Best For |
| --- | --- |
| `expenseeye-v1.7.1-arm64-v8a-release.apk` | Most modern Android phones & tablets (recommended) |
| `expenseeye-v1.7.1-armeabi-v7a-release.apk` | Older 32-bit ARM Android devices |
| `expenseeye-v1.7.1-x86_64-release.apk` | x86_64 Android emulators / ChromeOS |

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
