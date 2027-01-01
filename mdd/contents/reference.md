---
navTitle: Errors and runtimes
order: 3
---
# Errors and runtime support

## Error Handling

The SDK provides typed error classes for different failure modes:

```typescript
import {
  GumroadApiError,
  GumroadValidationError,
  GumroadNetworkError,
} from "gumroad-ts";

try {
  await gumroad.products.get("invalid-id");
} catch (error) {
  if (error instanceof GumroadApiError) {
    console.error(`API Error: ${error.message} (${error.statusCode})`);
    console.error("Response:", error.response);
  } else if (error instanceof GumroadNetworkError) {
    console.error("Network error:", error.message);
  } else if (error instanceof GumroadValidationError) {
    console.error("Validation error:", error.message);
  }
}
```

## Runtime Support

| Runtime | Version | Status |
|---------|---------|--------|
| Bun | 1.0+ | Primary target |
| Node.js | 16+ | Fully supported |
| Browsers | Modern | Supported (with bundler) |
