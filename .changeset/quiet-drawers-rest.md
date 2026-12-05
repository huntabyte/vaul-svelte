---
"vaul-svelte": patch
---

fix: `Drawer.Content` accepts `preventScroll` again (defaulting to the root's `modal`), and `noBodyStyles` stops the root writing `cssText` and `pointer-events` on `body` when the drawer opens or closes
