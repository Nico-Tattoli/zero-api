# ZERO API (Next.js)

API minima per `api.zeroplatform.ai`.

## Endpoint
- `GET /api/health` → `{ ok: true, service: "ZERO API", ts: <epoch_ms> }`

## Deploy con Vercel
1. Collega il repo a Vercel e importa come **Next.js**.
2. Non servono variabili d'ambiente per ora.
3. Dopo il deploy, aggiungi dominio `api.zeroplatform.ai` in **Settings → Domains**.

## Test locale
```bash
npm install
npm run dev
# apri http://localhost:3000/api/health
```
