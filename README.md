# orato.nl

[![Website](https://img.shields.io/badge/Website-orato.nl-1d99d6?style=for-the-badge)](https://orato.nl)
[![Next.js](https://img.shields.io/badge/Next.js-14.2.4-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-149eca?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06b6d4?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Developer](https://img.shields.io/badge/Developer-ArtNooijen-24292f?style=for-the-badge&logo=github)](https://github.com/ArtNooijen)

Official website project for **orato.nl**.

Beste bezoeker,

Deze website is tot stand gekomen in samenwerking met Art Nooijen. Dank voor je interesse. Ik wil je vragen respect te tonen voor de content van 'de [LICENSE](LICENSE)' en wens je veel leefplezier. 

Hartelijke groet, Ardie


## Developer

- GitHub: [ArtNooijen](https://github.com/ArtNooijen)

## Tech Stack

- Node.js 26.x (configured in Vercel project settings)
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Framer Motion
- Three.js / React Three Fiber

## Project Structure

Main application code is in:

`/orato`

Key folders:

- `orato/app` -> App Router pages, layouts, and site components
- `orato/components` -> reusable UI components
- `orato/public` -> static assets
- `orato/lib` -> utility functions

## Getting Started

Use Node.js 26.x for local development to match the Vercel runtime setting. Vercel applies this setting to new deployments; deployments built before the change retain their previous Node.js version.

The repository includes `mise.toml` and `.nvmrc` for Node.js 26. Use `mise install` with mise, or `nvm install` followed by `nvm use` with nvm. GitHub Actions also runs the tests on Node.js 26.

### 1. Install dependencies

```bash
cd orato
npm install
```

### 2. Run development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### 3. Build for production

```bash
npm run build
npm run start
```

### 5. Lint

```bash
npm run lint
```

## License

Proprietary software. All rights reserved.
See the [LICENSE](LICENSE) file for terms.
