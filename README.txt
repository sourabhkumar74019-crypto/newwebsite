ESSENCE POINT — MOBILE FIXED BUILD v2

Fixes:
1. Hero image compressed (PNG 1.9 MB -> WebP 182 KB, same 1672x941 resolution, near-lossless). index.html 2.7 MB -> 313 KB.
2. Sticky header was broken (overflow-x:hidden on both html and body). Fixed.
3. Hero grid columns/gap were being overridden on desktop and mobile. Fixed.
4. Mobile: branch cards now one per row with readable text; award cards no orphan; small text sizes raised.
5. Form inputs 16px on mobile (stops iPhone auto-zoom); phone field uses tel keyboard (allows +).
6. Duplicate "Speak with a counsellor" heading removed from the form.
7. Admin photo upload quality raised (1200px, quality .85).

For Vercel, upload/replace all project files together and redeploy.
