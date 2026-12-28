# Ludo Online

A responsive browser-based Ludo room game built as a standalone project.

## Project files
- `index.html` — complete HTML, CSS and JavaScript client.
- Supabase project: `Ludo-Online` (`xyvtbpyyoerbynyoesug`, Mumbai).

## Run locally
Open `index.html` in a modern browser while connected to the internet. The client loads Supabase JS from its CDN and connects to the configured Supabase project.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. After GitHub finishes publishing, the site URL is:
   https://madhusinghnewgmailcom2026.github.io/Ludo-Online/

## Current multiplayer backend
The browser uses the existing `ludo_rooms` table and the RPC functions:
`ludo_create_room`, `ludo_join_room`, `ludo_start_game`, `ludo_roll_dice`, `ludo_move_token`, and `ludo_leave_room`.

## Important security status
The existing database setup was created for initial testing. Its current public RLS policy and several `SECURITY DEFINER` RPC functions allow unauthenticated callers to submit arbitrary player IDs. Do not use this backend for a public production launch until identity-bound authorization, function permissions, room validation, and turn/leave edge cases have been hardened and tested. The browser key is a publishable key; never put a Supabase service-role or secret key in this repository.
