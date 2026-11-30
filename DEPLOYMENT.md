# Vercel deployment

Deploy the `codex/public-deployment` branch of KairoLabs-Frontend using the Vite preset, Node.js 24, root directory `.`, `npm ci --ignore-scripts --no-audit --no-fund`, `npm run build`, and output `dist`. The build entry points were reviewed and `init` removed.

Set VITE_USE_MOCKS=false and set all six API variables to the final HTTPS backend URL with `/api/v1` appended:

- VITE_API_BASE_URL
- VITE_VITAL_CARE_API_URL
- VITE_MEDITRACK_SENSOR_US_AD_API
- VITE_MEDITRACK_SENSOR_SUB_EST_API
- VITE_MEDITRACK_SENSOR_DV_API
- VITE_MEDITRACK_SENSOR_OP_TR_API

VITE variables are public. Never put database passwords or JWT secrets in them. Set the exact production frontend origin in Render's Cors__AllowedOrigins. Rebuild the frontend after changing environment variables.

Local verification: 20 unit tests passed, build passed. See the deployment validation records retained in the local workspace. Remote deployment and its URLs require confirmation from Vercel.
