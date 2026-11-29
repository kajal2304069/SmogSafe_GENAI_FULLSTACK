# SmogSafe 🌿
A responsive GenAI-ready community assistant for navigating winter smog and urban air pollution.

## Features
- Location-based air quality lookup using Open-Meteo geocoding + Air Quality APIs (no API key).
- AQI status and pollutant snapshot (PM2.5, PM10, ozone, nitrogen dioxide).
- Lifestyle-tailored daily routine for family, commute, outdoor activity, and home.
- Action cards with estimated impact explanations, practical indoor air tips, and greener alternatives.
- Daily checklist with progress saved in localStorage.
- Community challenge and shareable action plan.
- Built-in rule-based advisor; optional AI endpoint integration (`VITE_AI_ENDPOINT`) that accepts `{ prompt, context }` and returns `{ advice }`.
- Responsive, accessible design; demo mode if APIs are unavailable.

## Run locally
1. Install Node.js 18+.
2. `npm install`
3. `npm run dev`
4. Open the localhost URL printed by Vite.

## AI integration (optional)
Set `VITE_AI_ENDPOINT` to a backend endpoint you control. The frontend sends context and prompt only. Keep model credentials on your backend; never put private API keys in `VITE_*`.
Endpoint contract:
`POST { "prompt": "...", "context": { "city": "...", "aqi": 0, "profile": {...} } }`
Response: `{ "advice": "..." }`
If endpoint is not configured or fails, Smart Advisor uses its local personalized recommendations.

## Data & safety
Air quality is retrieved from Open-Meteo's public endpoints. Geocoding and AQ data may be unavailable for some locations; demo fallback is clearly labeled. This is general guidance, not medical advice. For severe pollution, follow local health advisories and seek professional advice for symptoms or vulnerable family members.
