# Metro Cement ERP

Web ERP for Metro Cement Limited (Kamonkoli, Budaka District, Uganda): production planning, raw materials, kiln, grinding, quality lab, silos, ready-mix, weighbridge and dispatch, sales with 18% VAT and EFRIS fields, dealers, procurement, finance, energy, payroll (Uganda PAYE and NSSF), attendance, machinery, electrical and mechanical logs, and fleet.

- `index.html`: the whole app (single page).
- `config.js`: Supabase project URL and publishable key.
- `vendor/supabase.js`: supabase-js 2.120.1 (UMD build).

Data is stored in Supabase (`erp_data`, one row per module) and staff sign in with Supabase Auth. Users are managed from Settings by the administrator or MD.

Hosted with GitHub Pages.
