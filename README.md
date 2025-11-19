Instagram Bulk Action Script (2025)

A safe, automated JavaScript tool to bulk unlike posts and bulk delete comments on Instagram's web interface.

This script runs directly in your browser console and is optimized for the 2025 "Bloks" UI layout. It includes smart waiting logic and specific element targeting to handle Instagram's latest "Delete" and "Unlike" confirmation popups automatically.

🚀 Features

Dual Mode: One script works for both Unliking Posts and Deleting Comments. It automatically detects which page you are on.

Smart Waiting: Automatically pauses and waits for the page to refresh between batches, preventing the script from breaking or clicking too early.

Bloks UI Support: Targets the specific div and span structures (including the _ap3a class buttons) used in the modern Instagram interface.

Popup Handling: Automatically detects and confirms the "Are you sure?" dialogs for both "Unlike" and "Delete" actions.

Safe Batching: Processes items in small batches (default: 30) to ensure account safety and avoid network errors.

⚠️ Disclaimer

Use at your own risk.
Automating actions on Instagram (liking, unliking, commenting) can trigger their anti-bot systems.

Action Blocked: If you see a message saying "Action Blocked," stop immediately and wait 24-48 hours.

Batch Size: Do not increase the batchSize above 50. The default of 30 is the safest "sweet spot."

Keep Active: Keep the browser window open and active while the script runs.

🛠️ How to Use

Log in to Instagram.com on a desktop browser (Chrome, Edge, Brave).

Navigate to Your Activity:

To Unlike Posts: Go to Your Activity > Interactions > Likes

To Delete Comments: Go to Your Activity > Interactions > Comments

Press F12 (or Ctrl+Shift+J / Cmd+Option+J) to open Developer Tools.

Click the Console tab.

Copy the code from instagram_bulk_action.js.

Paste it into the Console and press Enter.

⚙️ Configuration

You can adjust the settings at the top of the script to run faster or slower:

const CONFIG = {
    batchSize: 30,       // Items to select per round
    clickDelay: 300,     // Speed of selecting checkmarks (ms)
    actionDelay: 2000,   // Wait for menus/popups (ms)
};


🔧 Troubleshooting

Script stops after one batch?
This usually means the page took too long to refresh. Just refresh the page manually and run the script again.

"Select" button not found?
Ensure you are on the correct "Interactions" page. The script looks for the specific text "Select" in the header.

It selects items but doesn't delete?
Instagram may have temporarily blocked deletions for your session. Pause for an hour and try again.
