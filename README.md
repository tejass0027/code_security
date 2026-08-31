# Scan Bay

A browser-only tool that scans a project folder for secrets, leaked credentials, and files that shouldn't be pushed to a repo.

Drop a folder onto the page (or choose one) and it checks for API keys, tokens, private keys, `.env` files with real values, missing `.gitignore` entries, and a few risky code patterns. The scan runs entirely as JavaScript in the browser tab — nothing is uploaded anywhere.

## Usage

Open `scan-bay.html` in a browser.
