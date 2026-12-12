WISH EQUESTRIAN POS & VOORRAAD — GITHUB PAGES

Upload alle bestanden in deze map naar de hoofdmap van repository wish-equestrian-pos.
Schakel daarna GitHub Pages in via Settings > Pages > Deploy from a branch > main > /(root).

De frontend gebruikt Supabase-project pxjuzbqugiunygnszzwl. De Supabase publishable key staat in app.js; dit is een publieke client key. Zet nooit een service_role key in deze map.

Belangrijk: controleer na publicatie eerst inloggen, productlijst, voorraadmutatie en een testverkoop. De app is afhankelijk van de aanwezige Supabase RPC-functies en RLS-policies. De service worker cachet de frontend; databasehandelingen vereisen internet.
