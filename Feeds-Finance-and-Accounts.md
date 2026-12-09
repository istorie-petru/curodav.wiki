# Feeds, Finance and Accounts

Three smaller apps, each with its own page in the sidebar.

## Feeds

Feeds follows news sources and keeps links you want to read later. Its page has the views and sources on the left and the articles of the chosen one on the right. An article opens in a window over the page and is marked read; the window links to the original page.

- Add a source by its site or feed address. A fetcher keeps every source current in the background.
- Sources can be imported and exported as OPML.
- Saved links keep a title, an address, a keyword and a cover. Pineart's links moved here in 5.4.0.

The server keeps only the title and the first lines of each article, and every address it fetches must be a public one.

The phone app Curodav Feeds reads the same sources, grouped by keyword, with a whole-article mode. It sends one quiet digest in the morning and one in the evening with the articles of the feeds you marked important, and saves links from the browser's share menu.

## Finance

Finance keeps your accounts and transactions. It is a module: switch it on in Settings, Modules.

- Accounts are set up in the Finance settings, each with its currency and opening balance. Balances are always worked out, never stored.
- Transactions are added from the plus button or the Finance page, and carry tags like everything else.
- The ledger shows one month at a time, and statistics show spending by tag over time.

Transfers between your own accounts are never shown as spending. Scheduled payments were removed in 5.4.1; any you made stay in the database, hidden.

The phone app Curodav Purse adds an expense in seconds, offline too, and shows balances and spending by tag.

## Accounts

Accounts is a password vault. It is a module: switch it on in Settings, Modules.

The vault is a KeePass file, `accounts.kdbx`, next to the database and readable only by the app. KeePassXC, KeePassDX and Strongbox can open it too. Curodav's own additions to an entry, such as its type or a linked contact, are ordinary KeePass fields, so other programs keep them.

- Unlock it with its own password, a key file or both. It locks on request, at logout, after a time without use and when the app restarts.
- Entries keep their history, deleted entries go to a recycle bin, and one-time codes are shown with their countdown.
- A generator makes passwords, and a health check finds weak and reused ones.

A KeePass file made with Argon2d, KeePassXC's default, cannot be opened. Switch it to Argon2id in KeePassXC first, under Database Settings, Encryption.

The vault is the one place in Curodav that still edits an entry in a window, so a password is never saved by a stray click.
