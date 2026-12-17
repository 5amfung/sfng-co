# SFNG

Use Node.js 24 and pnpm. Run `pnpm install` to install dependencies.

| Command        | Purpose                                                       |
| -------------- | ------------------------------------------------------------- |
| `pnpm dev`     | Start the Astro development server.                           |
| `pnpm check`   | Run Vite+ formatting and lint checks, then check Astro types. |
| `pnpm format`  | Format source files with Vite+.                               |
| `pnpm lint`    | Lint source files with Vite+.                                 |
| `pnpm build`   | Build the static site in `dist/` for Vercel.                  |
| `pnpm preview` | Preview the production build locally.                         |

Run any script through Vite+ with `pnpm exec vp run <script>`.
