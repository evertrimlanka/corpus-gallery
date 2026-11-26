# Corpus Gallery

25 components rendering live from the scraped corpus — the only ones whose
import graph is satisfiable from what was captured.

Of 431 component files: **207 have no default export**, **101 import a
`@/registry/*` tree that was never scraped**, the rest need packages such as
`@base-ui/react`, `@ark-ui/react`, `radix-ui`, `react-aria-components`.

`scan-report.json` in the source repo records every blocker by count.
