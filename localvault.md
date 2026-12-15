# LocalVault browser extension: privacy policy

Last updated: 15 December 2026

LocalVault is published by Soflution Ltd (United Kingdom). Contact: contact@soflution.com.

The LocalVault browser extension helps you save, generate and fill credentials using LocalVault Desktop on your computer. It does not require a Soflution account or send your vault contents to Soflution.

## What the extension processes and why

- **Website addresses and browsing history.** The extension checks tab and embedded frame URLs to match accounts to sites, update the toolbar badge and apply site preferences. It looks for icons in the browser's local favicon cache first. It remembers recent item identifiers and timestamps by site to show relevant accounts first.
- **Website content and user activity.** To recognize sign-ins, including multi-step sign-ins, the extension examines page content and form fields and responds to input, button clicks, Enter key presses and form submissions. It can temporarily hold a username, password and page address before you decide whether to save or update a login. It also records the time of extension activity for automatic locking.
- **Authentication information.** LocalVault handles usernames, passwords, passkey requests, verification codes and recovery codes. It can recognize newly displayed API keys and tokens and offer to save them. When you request a QR code scan, it can capture the visible area of the active tab, including other visible content, and decode the image locally.
- **Identity and payment information.** LocalVault processes names, email addresses, phone numbers, postal addresses and payment card details to save or fill the corresponding fields.

## Storage and control

The extension communicates with LocalVault Desktop through a local native messaging host. Saved vault items are stored in your encrypted desktop vault. You can manage or delete them in LocalVault Desktop. Any device synchronization or vault sharing you configure in the desktop app is separate from browser storage.

Chrome's local extension storage holds preferences, site exclusions, lock settings, activity timestamps and recent item references. The recent list is limited to five items per site and 200 sites. Temporary data such as pending login details and popup state can stay in memory or Chrome's session storage until cleared or the browser session ends.

You can exclude sites in the extension settings, lock LocalVault or revoke browser access in LocalVault Desktop. Removing the extension from Chrome clears its extension storage, not your desktop vault.

The extension can keep up to 256 site icons in the browser profile, outside the encrypted vault. Each cached image is a small PNG indexed by a hash of the site address or page path, without query parameters or fragments. The images may identify websites. They can remain after you lock the vault.

## When data leaves the extension

- When you open the unlocked extension on a site and its icon is missing, the extension can request the icon from that same HTTPS origin. You can also request a missing icon for another site from its entry menu. The site receives the icon request and your IP address. These requests omit cookies, referral information, query parameters and fragments. The extension does not send your saved credentials to fetch icons or use a third-party icon service.

- When LocalVault fills a form, the website can read the filled values, even before submission. If you enable automatic submission, LocalVault can submit the form for you. Passkey responses go to the requesting site.
- When you copy an item, its contents go to the system clipboard, where other applications may be able to read them.
- If you choose to report a filling problem, the extension opens a GitHub issue form. The page's hostname may be included in the URL sent to GitHub when the form opens, even if you never submit it. Submitted issues are public. Never include credentials or personal information in a report.

## Limited use

Soflution does not sell user data or use it for advertising, analytics, credit scoring or lending. The extension uses the data described above only to provide its password management features and related support.

## Changes
Any change to this policy will be published at this address with a new date.
