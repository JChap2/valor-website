# Valor Christian Church — website

One static page. `index.html` is published from `Valor/docs/valor-site.html`:
edit it there, then copy it here. The page reads the church record (service
times, address, announcements) live from Supabase, so day-to-day changes are
made in the app or the admin page, not here.

`admin/index.html` is the staff editor (copy of `Valor/docs/valor-admin.html`),
served at /admin. It is a public URL on purpose: who may change what is decided
by row-level security in the database, not by the page being hard to find, and
it signs out anyone whose profile is not admin or pastor.

Served by GitHub Pages at the domain in `CNAME`.
