# DZOFT Automate — v0.1 prototype

Static interactive UI prototype. No Vercel, dependencies, backend, licences, or secrets required. Open index.html in a browser. English and French; responsive desktop/mobile. Demo workflow creation, template-based planning, account type selection, activation, simulated tests, pause/resume/delete, local run history, JSON export and reset. The planner uses keywords and fixed templates, not an LLM; extra requirements are not implemented. Tests are simulated success records, not real validation or executions. No OAuth, Microsoft Graph, native Power Automate deployment, background execution, or data transmission. Do not input personal or confidential data. All demo records are browser-local, not synced.

## GitHub Pages
Create a new repository named dzoft-automate, with a README (initializes main). Upload index.html and .nojekyll to the repository root. Go to Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save. GitHub Pages on a free personal account requires a public repository; do not commit secrets. The repository name is provisional. The site URL is shown in Settings > Pages after deployment.

## Next technical milestone
Register a Microsoft identity application supporting personal and work/school accounts. Test delegated OAuth using an appropriate library (authorization code with PKCE); then test narrow Graph scopes and a real read-only action. A server-side scheduler and secure token storage would be required for unattended automation. Native Power Automate deployment remains a separate unproven Dataverse/licensing spike. Do not claim production readiness, compliance or live integrations.

GitHub Pages deployment enabled.
