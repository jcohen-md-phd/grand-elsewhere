# The Grand Elsewhere
A static GitHub Pages site and Warden toolkit for Mothership adventures aboard the Grand Elsewhere.

## Player website
- `index.html` — Permanent welcome page, destination guide, corporate lore and character creation
- `voyage_briefing.html` — Public itinerary, events, and welcome message; shares the selected public manifest via Voyage Manager.
- `visual-deck.html` — Ship experiences and gallery
- `ship-map.html` — Interactive deck maps and searchable directory
- `grand_elsewhere_player_manifest.html` — Standalone passenger manifest; share a voyage-specific link from Voyage Manager. Not part of general player navigation.

## Warden
- `gm-dash.html` — Main dashboard
- `warden_voyage_manager.html` — Master roster, NPC Console, and shareable voyage links
- `shrimp_story_console.html` — The Infinite Shrimp Incident
- `stowaway_story_console_v07.html` — The Stowaway
- `gm-locations.html` — Location reference, linked from Voyage Manager

- `personal_directives.html` — Warden-only table of 20 optional secret player objectives

## Supporting files
- `voyage_cast.json` — Shared fictional character catalog and default voyage presets
- `manifest_public.json` — Compatibility roster for direct manifest links without a voyage selection
- `site.css`, `site.js` — Shared guest-site styling and behavior
- `old_files/` — Archived earlier pages and superseded standalone NPC tools; see the archive README.

## Use and deployment
GitHub Pages serves the root of the `main` branch. No external database or token is needed for sharing voyage links. In Voyage Manager, edit Public voyage briefing for the selected voyage, then copy its player briefing link. Each link is a snapshot of the public particulars and roster; send a new one after editing. Briefing edits are saved per voyage in local storage and private backups. Warden notes and tracking state are local to the browser; export backups before moving devices. Warden pages and the fictional master catalog are publicly accessible to anyone who knows the URL, although they are not linked from the guest navigation.
