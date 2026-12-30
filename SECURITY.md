# Security policy

Stockroom is a portfolio demo, not a product. There are no releases or supported
versions: only `main`, which is what gets deployed.

## Reporting a problem

Please open a
[private security advisory](https://github.com/jdoan5/stockroom/security/advisories/new)
rather than a public issue. This is a personal project maintained in spare time,
so expect a reply within about a week. There is no bounty.

## Open on purpose

These are choices, so there's no need to report them:

- **The live demo has no login.** Anyone can add products, adjust and transfer
  stock, and receive purchase orders, and everyone sees the result.
- **Changes stay until the demo is re-seeded.** All of the data is made up. Please
  don't enter anything personal or private.

## What protects the rest

- The app's database user can read, and can run four stored procedures. It can't
  insert, update or delete in any table directly.
- Every query is parameterised, and every write needs an anti-forgery token.
- Passwords are kept out of the repo: in a gitignored `.env` locally, and in a
  Container Apps secret in Azure.
- CodeQL scans the code on GitHub.
