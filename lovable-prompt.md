Redesign the "Choose your portal" page (the one with the "ArkBio Dashboard — Internal staff" and "Clinic Portal" cards).

Replace that page's content with the attached component, PortalChooser.tsx, exactly as written. Save it as src/components/PortalChooser.tsx and render it as the whole page (full screen, no site header or footer on this page).

Rules:
1. Keep the existing links. Set STAFF_HREF to the route the "Open dashboard" link uses now, and CLINIC_HREF to the route "Open portal" uses now. If those routes use react-router, swap the <a href> tags for <Link to> but keep the same className and data-path attributes.
2. Don't convert the styles to Tailwind and don't change the colours, sizes, animations or hover effects. The styles are scoped under .ab-home so they won't affect other pages.
3. The page uses the Fraunces and Inter fonts the site already loads. If they aren't loaded on this page, add them from Google Fonts.
4. Don't change any other page.
