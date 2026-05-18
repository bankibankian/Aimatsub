# Frontend fintech restructuring - TODO

## Phase 1: Blueprint + scaffold
- [ ] Create `public/app/` module structure under: admin/super-admin/merchant + each feature module (wallet, transfers, etc.)
- [ ] For each existing `public/admin/*.html`, create a matching feature folder under `public/app/admin/...` (or feature-level folders where appropriate)
- [ ] In each feature folder create: `page.html`, `style.css`, `script.js`, plus `components/` or `assets/` only if needed

## Phase 2: Safe migration
- [ ] Keep legacy `public/admin/*.html` as redirect/wrapper files pointing to new `public/app/.../page.html`
- [ ] Ensure redirect/wrapper preserves relative asset paths
- [ ] Verify admin shell initialization still works

## Phase 3: Link consistency + cleanup
- [ ] Update navigation/menu links (if they reference old paths)
- [ ] Keep non-admin landing pages unchanged unless they break
- [ ] Remove or deprecate unused old assets only after verification

## Verification
- [ ] Start server and open: admin/dashboard, admin/merchants, admin/wallet, admin/transactions
- [ ] Confirm CSS/JS load from new folders
- [ ] Confirm API calls still work (no path regressions)

