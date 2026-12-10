# Scan Bay

**Check your project for leaked passwords and secret keys before you push it to GitHub.**

**Try it live:** https://tejass0027.github.io/code_security/

It's easy to accidentally upload an API key, a password, or a private settings file to a public GitHub repo, and once it's public, anyone can find it. Scan Bay checks a project folder for these mistakes before they happen.

## What it looks for

- API keys and access tokens
- Private keys
- `.env` settings files that contain real passwords or keys
- Important files missing from `.gitignore` (the list of files Git should never upload)
- A few risky coding patterns that often expose secrets

## How to use it

1. Open the live link above in any web browser
2. Drag your project folder onto the page, or click to choose it
3. Read the results and fix anything it flags before pushing

## 100% private

The scan happens entirely inside your browser tab. **Your files are never uploaded anywhere.** No account, no install, and no internet connection is needed.
