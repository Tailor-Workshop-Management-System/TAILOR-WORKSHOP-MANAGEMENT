# Database Design Decisions
## Rules
- IDs (UUIDs) are created on the phone, so offline records never clash.
- No real deletes: records are marked with deleted_at.
- Every record is tied to a shop. Add shop_id to every table when building (the diagram shows it only on some). The backend checks it on every route.
- The balance is calculated from price minus payments, not stored.
- Payments are only added. Mistakes get a correcting entry.
- Measurements are kept as history.
- Records belong to the shop. A worker who leaves is set to inactive.
- Every table has updated_at, deleted_at and sync_status (phone only).
## Sync
- Save on the phone first. Push changes, then pull what is new.
- Latest edit wins, except payments, which are append only.
- The server checks permissions when changes arrive.
- Unsynced records upload before an old device is logged out.
## Security
- Signed login tokens that expire. PIN stored only as a hash, on the phone.
- Encrypt data on the phone and server. Restrict Momo screenshots.
- Security review before launch.
## Open questions
- How often does one worker work in several shops?
- What price do tailors find fair after using the app?
