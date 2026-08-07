## 2025-02-18 - Static Image Asset Optimization without Package Manifest

**Learning:** Standard frontend optimization commands via `npm` or `pnpm` will fail if the project structure lacks a `package.json` file. However, significant asset performance improvements are still possible by manually installing and executing tools like `pngquant` and `optipng` via `apt-get` on static image files located in the `client/public/` directory.

**Action:** Before assuming standard frontend performance scripts can be run, always verify the presence of a `package.json`. If missing, utilize system-level tools to optimize static assets (e.g., `pngquant` and `optipng` for images) as a valid and effective alternative optimization strategy.
