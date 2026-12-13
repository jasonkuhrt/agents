---
"@cloudflare/worker-bundler": patch
---

`createTypescriptLanguageService` takes an optional `libFiles` map of TypeScript's library declarations and uses it instead of fetching them from the npm registry ([README](https://github.com/cloudflare/agents/tree/main/packages/worker-bundler#with-preloaded-typescript-libraries)).
