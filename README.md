# E-Commerce Platform

A full-stack e-commerce application built with Next.js and Payload CMS. Supports product catalogues, shopping cart, checkout flow, authentication, and content management with a headless CMS backend.

## Features

- **Product Catalogue** — Browsable store with categories, filtering, and search
- **Shopping Cart** — Persistent cart with real-time updates
- **Checkout** — Stripe-integrated payment processing
- **Authentication** — User accounts with order history
- **CMS** — Payload-powered admin panel for managing products, pages, and media
- **SEO** — Auto-generated meta tags, sitemaps, and structured data

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, TypeScript |
| CMS | Payload CMS |
| Payments | Stripe |
| Database | MongoDB |
| Styling | SCSS modules |
| Deployment | Docker |

## Getting Started

```bash
yarn install
cp .env.example .env    # Configure environment variables
yarn dev                 # Start development server
```

## Architecture

```
e-commerce/
├── src/
│   ├── app/            # Next.js App Router pages
│   ├── components/     # Reusable UI components
│   ├── collections/    # Payload CMS collection schemas
│   ├── blocks/         # Layout builder blocks
│   └── providers/      # React context (auth, cart, theme)
├── payload.config.ts   # CMS configuration
└── next.config.js      # Next.js configuration
```

## Context

Built as a full-stack web development project exploring headless CMS architecture, server-side rendering, and modern payment integration patterns.
