# Business Systems Portal

The BSP frontend uses Svelte 5 and Vite 8. It provides an application catalog for POS and ERP, with sign-in and organization onboarding.

## Run locally

1. Copy `.env.example` to `.env`.
2. Set `VITE_API_PATH` to the Laravel API base URL, ending in `/api`.
3. Set `VITE_POS_APP_URL` and `VITE_ERP_APP_URL` to the application URLs.
4. Run `npm install`, then `npm run dev`.

Application links come from environment configuration. If a URL is missing, the application remains visible but cannot be opened.

## Backend integration

The BSP backend runs in `laract-api` and shares authentication data with POS. The frontend uses `/bsp/login` and `/bsp/register` so portal sessions use Sanctum without selecting a branch. Registration creates the company, owner, and first branch, then opens the portal. Real email verification is skipped during development.

The BSP Sanctum session authenticates the portal only; it is not single sign-on. POS and ERP continue to manage their own application sessions after a user opens them.
"# bsp" 
