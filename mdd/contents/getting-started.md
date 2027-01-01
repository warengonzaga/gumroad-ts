---
navTitle: Getting started
order: 1
---
# Getting started

## Installation

```bash
# bun
bun add gumroad-ts

# npm
npm install gumroad-ts

# pnpm
pnpm add gumroad-ts

# yarn
yarn add gumroad-ts
```

## Quick Start

```typescript
import { GumroadClient } from "gumroad-ts";

const gumroad = new GumroadClient({
  token: "your-access-token",
});

// Get authenticated user
const { user } = await gumroad.user.get();
console.log(user.name);

// List all products
const { products } = await gumroad.products.list();
console.log(products);
```

## Configuration

### Access Token

You can provide the access token directly or via environment variable:

```typescript
// Direct token
const gumroad = new GumroadClient({ token: "your-access-token" });

// From environment variable (GUMROAD_ACCESS_TOKEN)
const gumroad = new GumroadClient({ token: process.env.GUMROAD_ACCESS_TOKEN! });
```

### Custom Base URL

```typescript
const gumroad = new GumroadClient({
  token: "your-access-token",
  baseUrl: "https://custom-api.example.com/v2",
});
```

> [!IMPORTANT]
> Keep your access token private. Never embed a privileged token in publicly shipped frontend code.

Continue to the [API reference](./api-reference.md).
