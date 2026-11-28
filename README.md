# Berry

Berry is a personal assistant that connects to Google Workspace with **read-only** access to Gmail, Google Calendar, Google Drive, Google Docs, Google Sheets, and Google Contacts.

## Documentation

- Homepage: https://fxghesa.github.io/berry/
- Privacy Policy: https://fxghesa.github.io/berry/privacy.html
- Terms of Service: https://fxghesa.github.io/berry/terms.html

## Google OAuth scopes (read-only)

Berry requests only the following scopes, all read-only:

- `gmail.readonly` — search and read Gmail messages
- `calendar.readonly` — list calendar events
- `drive.readonly` — search and read Drive files
- `documents.readonly` — read Google Docs
- `spreadsheets.readonly` — read Google Sheets
- `contacts.readonly` — list Google Contacts

Berry cannot send or modify email, create or delete calendar events, or edit Drive files.

## Notes

- Do not install the `gws` CLI. The Python client is used intentionally to preserve the read-only scope restriction.
- Scope patches in `setup.py` and `google_api.py` may be overwritten by `hermes update`. Verify the `SCOPES` list still contains only `.readonly` entries before re-authorizing.
- Do not commit secrets, tokens, or OAuth codes to this repository.

## Contact

Support: gcoltonwhite84@gmail.com
