MOVE PILOT V14 CONNECTION FIX
Keeps all V13 features and adds:
- Validates the Supabase Project URL
- Validates sb_publishable_ keys
- Removes accidental /rest/v1 from the URL
- Removes accidental SUPABASE_PUBLISHABLE_KEY= prefix
- Tests the connection before saving
- Shows exact connection errors
- Adds Clear Saved Connection button

No new Supabase SQL is required.
