# Feeds, Finance and Accounts

Three smaller apps, each with its own page in the sidebar.

## Feeds

Feeds follows news sources and keeps links you want to read later. Its page has Unread, All articles, Saved and Links as tabs in the header. An article opens in a window over the page and is marked read; the window links to the original page.

- Add a source by its site or feed address. A fetcher keeps every source current in the background.
- Sources can be imported and exported as OPML.
- Saved links keep a title, an address, a keyword and a cover. Pineart's links are the links with the keyword Pineart.
- Each source has a keyword, an importance (high, medium or low) and a limit of kept articles. Sources and links are `.rss` and `.link` files in the explorer's Feeds folder.

The server keeps only the title and the first lines of each article, and every address it fetches must be a public one.

The phone app Curodav Feeds reads the same sources, grouped by keyword, with a whole-article mode. It sends one quiet digest in the morning and one in the evening with the articles of the feeds you marked important, and saves links from the browser's share menu.

## Finance

Finance is a manual ledger: you type what happens, and nothing is imported from banks. It is a module: switch it on in Settings, Modules. Its header has three tabs.

- Transactions shows one month at a time: the month's sums on one line, your monthly limits, then Income and Expenses with their totals, and the transfers under a heading of their own. Transactions carry tags like everything else. A transfer between two currencies records what it arrives as, and transfers never count as income or spending.
- Accounts groups your accounts into Everyday, Savings and Credit, each with its balance and currency, a six-month line, and a line that says what is worth knowing: what a card owes of its limit, how near a savings goal is, or this month's change. Net worth shows as one small card per currency. An account opens in the right panel with a year's line and its latest transactions. Set balance records the difference as a correction. Closing an account hides it and keeps its history.
- Insights reads one year in one currency from the top down: income, spent, left and put into savings, then the months, newest first, then the tags with their share of the spending.

A monthly limit can be set per tag and currency. It shows on the month as a bar, with a dot once it is over, and never blocks or warns. The Decimals setting shows amounts always with cents, without an empty .00, or rounded. There are no scheduled payments.

The phone app Curodav Purse adds an expense in seconds, offline too, and shows balances and spending by tag.

## Accounts

Accounts is a password vault. It is a module: switch it on in Settings, Modules.

The vault is a KeePass file, `accounts.kdbx`, next to the database and readable only by the app. KeePassXC, KeePassDX and Strongbox can open it too. Curodav's own additions to an entry, such as its type or a linked contact, are ordinary KeePass fields, so other programs keep them.

- Unlock it with its own password, a key file or both. It locks on request, at logout, after a time without use and when the app restarts.
- Entries keep their history, deleted entries go to a recycle bin, and one-time codes are shown with their countdown.
- A generator makes passwords, and a health check finds weak and reused ones.

A KeePass file made with Argon2d, KeePassXC's default, cannot be opened. Switch it to Argon2id in KeePassXC first, under Database Settings, Encryption.

The vault is the one place in Curodav that still edits an entry in a window, so a password is never saved by a stray click.
