MOVE PILOT V15 REPAIR

Fixes:
- Removes the bad pre-login profiles-table connection test
- Uses the Supabase Project URL + sb_publishable_ key normally
- Keeps login behind Supabase Auth
- Shows clear connection messages
- New V15 PWA cache name
- Deletes all older Move Pilot caches on activation
- Forces index.html to prefer the network so GitHub updates appear immediately
- Adds a visible V15 Repair label on the connection screen

No new Supabase SQL is required.

Upload these files to the existing GitHub move-pilot repository and replace the current files.
After GitHub Pages finishes deploying, fully close Move Pilot on iPhone and reopen it.
