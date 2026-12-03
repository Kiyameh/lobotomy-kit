**Strict Linting:** All generated code must pass standard linter rules.

**Strictly forbidden** to use comments to bypass the linter (e.g., `// @ts-ignore`, `/* eslint-disable */`) unless explicitly requested.

**Formatting:** All generated code must be correctly formatted.

**TypeScript:** Always use TypeScript with `strict: true`. The use of `any` is forbidden. Prioritize `unknown`, generics, or type guards. Use interfaces for object definitions.
