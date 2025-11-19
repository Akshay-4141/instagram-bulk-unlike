Instagram Bulk Unlike Script (2025 Updated)

A safe, automated JavaScript tool to bulk unlike posts on Instagram's web interface. This script runs directly in the browser console, targeting the modern Instagram "Bloks" UI and using smart waiting logic to prevent "Action Blocked" errors.

🚀 Features

Smart Waiting: Automatically pauses and waits for the page to refresh between batches, preventing script breakage.

Bloks UI Support: Specifically targets the complex div and span structures used in the current Instagram layout.

Safe Batching: Unlikes posts in small batches (default: 30) to avoid hitting server payload limits.

Popup Handling: Automatically detects and confirms the "Are you sure?" dialogs.

Configurable: Easy-to-change settings for speed and batch size.

⚠️ Disclaimer

Use at your own risk.
Automating actions on Instagram (liking, unliking, following) can trigger their anti-bot systems.

This script is designed to be slow and "human-like" to minimize risk.

If you see a message saying "Action Blocked," stop immediately and wait 24-48 hours.

Do not increase the batchSize above 50.

🛠️ How to Use

Log in to Instagram.com on a desktop browser (Chrome, Edge, Brave).

Go to More (Hamburger Menu) > Your Activity > Likes.

Press F12 (or Ctrl+Shift+J / Cmd+Option+J) to open Developer Tools.

Click the Console tab.

Copy the code from instagram_unlike_script.js.

Paste it into the Console and press Enter.

Keep the tab open and active while the script runs.

⚙️ Configuration

You can adjust the constants at the top of the script:

const CONFIG = {
    batchSize: 30,       // Posts to select per round (Keep < 50)
    clickDelay: 300,     // Time (ms) between clicks
    actionDelay: 2000,   // Time (ms) to wait for menus/popups
};


📝 Search Description

Automated script to bulk unlike Instagram posts via browser console. Features smart waiting, batch processing to avoid bans, and support for the 2025 Bloks UI.
