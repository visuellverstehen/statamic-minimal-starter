# Minimal Starter Kit for Statamic

> A minimal starter kit with pre-configured Prettier and ESLint for Statamic projects.

## Features

- Pre-configured Prettier with Antlers and Tailwind CSS support
- ESLint setup for clean JavaScript code
- Vite build system with Laravel integration
- Tailwind CSS v4 ready

## Installation

Install the starter kit via the Statamic CLI:

```bash
statamic new my-site visuellverstehen/statamic-minimal-starter
```

### Quick Init

For a fully automated setup with Statamic Pro and Git:

```bash
statamic new my-site visuellverstehen/statamic-minimal-starter --pro --git --no-interaction
```

## Usage

After installation, run:

```bash
npm install
npm run dev
```

## Available Scripts

- `npm run dev` - Start Vite development server
- `npm run build` - Build for production
- `npm run check` - Run Prettier and ESLint checks
- `npm run fix` - Auto-fix Prettier and ESLint issues

## License

[MIT](LICENSE)