---
'@tanstack/router-core': patch
---

Stop the bundler's preload helper from fetching CSS that was already inlined by TanStack Start. The dehydrated manifest now lists the inlined stylesheet URLs, and hydration adds a disabled `<link rel="stylesheet">` for each of them before route chunks load, so the preload helper sees the CSS as already present. The server-rendered HTML is unchanged.
