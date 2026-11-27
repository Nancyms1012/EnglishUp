# EnglishUp: contexto para el agente

Lee este archivo al empezar cualquier chat sobre este proyecto. Detalle ampliado en `docs/PROJECT_CONTEXT.md` y `docs/SETUP_GUIDE.md`.

## Qué es
PWA para aprender inglés, pensada para hispanohablantes con nivel básico. Dueña: Nancy (GitHub Nancyms1012). La interfaz va en español. Nancy prefiere explicaciones paso a paso y no puede instalar software en su equipo de trabajo, así que todo se despliega con `git push` o desde paneles web.

## Enlaces
- Producción: https://englishup.raceclubhub.com
- Repo: https://github.com/Nancyms1012/EnglishUp (rama `main`; push = deploy automático en Cloudflare Pages)
- Supabase: proyecto `weeorotirsztgbbbsxqg` (https://weeorotirsztgbbbsxqg.supabase.co)

## Stack
React 19, Vite, Tailwind CSS 4, react-router-dom, lucide-react, Supabase (auth y base de datos), Resend (SMTP), Cloudflare Pages, Web Speech API (audio y reconocimiento de voz).

## Comandos
En el sandbox `npm` no está en el PATH. Usar:
`source /root/.nvm/nvm.sh && cd /projects/sandbox/EnglishUp && npm run build`

## Configuración de servicios (sin secretos)
- Variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_APP_URL` (en `.env` local, que no se sube a Git, y en Cloudflare Pages).
- Auth: email con confirmación y Google OAuth. Redirect URI de Google: `https://weeorotirsztgbbbsxqg.supabase.co/auth/v1/callback`.
- Emails: Resend por SMTP (`smtp.resend.com`, puerto 465, usuario `resend`, remitente `noreply@raceclubhub.com`). Dominio `raceclubhub.com` verificado.
- `public/_redirects` con `/* /index.html 200` para el enrutado SPA.
- Tablas (`supabase/schema.sql`): `profiles`, `user_progress`, `quiz_results`, `daily_activity`, con RLS por usuario.
- No guardar nunca en el repo: service_role key, API key de Resend, Client Secret de Google.

## Reglas de producto ya decididas
- Niveles por XP: 1 Principiante (0), 2 Básico (100), 3 Intermedio Bajo (300), 4 Intermedio (600), 5 Avanzado (1000).
- XP solo en ejercicios evaluativos: +10 en Quiz, Escucha, Escritura, Pronunciación (similitud >= 70%) y Lectura.
- Flashcards no dan XP (son de estudio).
- Flashcards: frente en inglés con audio, reverso en español con oración de ejemplo y su audio. La sesión termina al revisar todas las tarjetas.
- La página Progreso tiene botón de reiniciar progreso con confirmación.
- Audio de oraciones de ejemplo en Flashcards, Quiz y Escritura.
- Vocabulario: 118 entradas (niveles 1 a 4, 10 categorías), 31 frases del día, 6 textos de lectura. Las traducciones a fr/it/pt/de ya están en los datos.

## Estructura
- `src/pages`: Landing, Login, Register, ForgotPassword, Dashboard, Flashcards, Quiz, Listening, Writing, Reading, Pronunciation, Progress.
- `src/context`: `AuthContext`, `ProgressContext` (XP, nivel, racha, reinicio).
- `src/components`: `Layout`, `ProtectedRoute`, `LevelUpModal`, `XPNotification`.
- `src/data/vocabulary.js`, `src/lib/constants.js` (idiomas, categorías), `src/lib/supabase.js`.

## Pendiente
- Nancy preguntó por agregar Latín. Se le explicó que los navegadores no tienen voz en latín (Flashcards, Quiz, Escritura y Lectura sí funcionarían). Falta su respuesta: solo Latín o también activar francés, italiano, portugués y alemán (`available: true` en `LANGUAGES` y un selector de idioma en la UI).
- Ideas: más vocabulario, repetición espaciada, modo oscuro.
- Verificar con Nancy que el reinicio de progreso borra bien los datos en Supabase.
