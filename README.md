# MyHab

A Next.js application with Vercel Web Analytics integrated.

## Features

- ✅ **Vercel Web Analytics** - Track visitors and page views automatically
- ✅ **Next.js 15** with App Router
- ✅ **TypeScript** support
- ✅ **ESLint** configured
- ✅ Ready for deployment to Vercel

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- A Vercel account for analytics and deployment

### Installation

Install the dependencies:

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build

Create a production build:

```bash
npm run build
```

### Lint

Check code quality:

```bash
npm run lint
```

## Vercel Web Analytics

This project comes with Vercel Web Analytics pre-configured. The `Analytics` component from `@vercel/analytics/next` is already integrated in the root layout (`app/layout.tsx`).

### Enabling Analytics on Vercel

1. Deploy your app to Vercel
2. Go to your [Vercel dashboard](https://vercel.com/dashboard)
3. Select your project
4. Click the **Analytics** tab
5. Click **Enable**

Once enabled and deployed, your app will automatically start tracking:
- Page views
- Visitor data
- Web vitals metrics

### Viewing Analytics Data

After deployment and with analytics enabled, you can view your data:

1. Go to your [Vercel dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Analytics** tab

You should see a Fetch/XHR request in your browser's Network tab from `/_vercel/insights/view` when you visit any page.

## Deploy to Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new).

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel deploy
```

Alternatively, connect your Git repository to Vercel for automatic deployments on every push to main.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Web Analytics Documentation](https://vercel.com/docs/analytics)
- [Vercel Web Analytics Package](https://vercel.com/docs/analytics/package)
- [Custom Events](https://vercel.com/docs/analytics/custom-events)

## Project Structure

```
myhab/
├── app/
│   ├── layout.tsx      # Root layout with Analytics component
│   ├── page.tsx        # Home page
│   └── globals.css     # Global styles
├── public/             # Static assets (created automatically)
├── .eslintrc.json      # ESLint configuration
├── .gitignore          # Git ignore rules
├── next.config.ts      # Next.js configuration
├── package.json        # Dependencies and scripts
├── tsconfig.json       # TypeScript configuration
└── README.md           # This file
```

## License

MIT
