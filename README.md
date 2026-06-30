# GeoHouse - Frontend

Interface web do GeoHouse, feita em **Vue 3 + Vite**.

O backend (API) fica em um repositorio separado: **geohouse-back**.

## Rodar localmente
```bash
npm install
npm run dev
```
Abre em http://localhost:5173. Em desenvolvimento, as chamadas `/api/...`
sao redirecionadas para `http://127.0.0.1:8000` (o backend local) pelo proxy
do Vite — veja [vite.config.js](vite.config.js).

## Conexao com a API
O front usa a variavel `VITE_API_URL`:
- **Local**: vazia -> usa o proxy do Vite (`/api`).
- **Produdcao**: defina `VITE_API_URL` com a URL publica do backend, ex:
  `https://geohouse-back.onrender.com`.

## Deploy (Render)
Site estatico. Veja [render.yaml](render.yaml). Build `npm install && npm run build`,
pasta publicada `dist`.
