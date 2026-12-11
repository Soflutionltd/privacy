# LocalVault browser extension: privacy policy

Last updated: 11 December 2026

LocalVault is published by Soflution Ltd (United Kingdom). Contact: contact@soflution.com.

## What the extension does
The LocalVault browser extension connects to the LocalVault desktop application installed on your own computer so you can autofill passwords, TOTP two-factor codes, identities, and payment cards, and generate strong passwords directly in your browser.

## Data it handles
- Local extension preferences (such as autofill, badge display, inactivity lock timeout, and auto-submit toggles) stored locally in `chrome.storage.local`.
- The current tab domain/origin used strictly to ask your local LocalVault desktop app for matching credentials.
- Cached website icons read exclusively from your browser's local `/_favicon/` cache (no external network requests) so LocalVault Desktop can display icons offline.
- Form fields on the active page when you explicitly choose to autofill or save a login.

## Where it goes
All communication happens exclusively on your own machine between this extension and the LocalVault native messaging host (`com.localvault.host`), encrypted end-to-end with ephemeral X25519 keys. LocalVault has no cloud servers, no user accounts, no telemetry, no analytics, and no advertising. Nothing ever leaves your computer.

## Sharing and sale
Soflution Ltd does not collect, access, store, sell, rent, or share any of your data.

## Your control
You can lock your vault, revoke the browser connection, or uninstall the extension at any time from LocalVault Desktop or `chrome://extensions`.

## Changes
Any change to this policy will be published at this address with a new date.
