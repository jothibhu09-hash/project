# CAREERLY – AI Career Discovery & Guidance

Interactive 3D career guidance prototype for college students: profile wizard, aptitude test, career matching, skill gap analysis (radar chart), learning roadmap, projects, demo job explorer, career chat assistant and readiness dashboard.

## Run locally
```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build in dist/
```

## Tech
Vite + TypeScript, Three.js (3D universe), SVG charts, localStorage persistence. Matching runs client-side on mock data, so no API keys are needed.

## Structure
```
index.html        page shell
src/main.ts       app logic (data, matching, roadmap, views, 3D scene)
src/style.css     styles
.github/workflows/deploy.yml   GitHub Pages auto-deploy
```

## Deploy
Push to `main`; in repo Settings → Pages set Source to "GitHub Actions". The workflow builds and publishes automatically.

## Notes
Job listings are demo data. The readiness score is an educational progress indicator, not a guarantee of employment.
