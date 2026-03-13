# to-do-list
you will not waste your time 
2026-03-13T22:25:34Z info: Deployment: ba889c08-6e4d-4280-89ea-53864a639600
2026-03-13T22:25:34Z info: Build: 45894d7e-c35f-44c9-aa74-a0ac7a4d3312
2026-03-13T22:25:34Z info: Running Security Scan
2026-03-13T22:26:00Z info: Security Scan Complete
2026-03-13T22:26:00Z info: Connecting to builder
2026-03-13T22:26:01Z info: Builder connected
2026-03-13T22:26:01Z info: Installing packages
--> pnpm install

Scope: all 9 workspace projects

Lockfile is up to date, resolution step is skipped

Already up to date


   ╭──────────────────────────────────────────╮
   │                                          │
   │   Update available! 10.26.1 → 10.32.1.   │
   │   Changelog: https://pnpm.io/v/10.32.1   │
   │     To update, run: pnpm add -g pnpm     │
   │                                          │
   ╰──────────────────────────────────────────╯


. preinstall$ sh -c 'rm -f package-lock.json yarn.lock; case "$npm_config_user_agent" in pnpm/*) ;; *) echo "Use pnpm instead" >&2; exit 1 ;; esac'

. preinstall: Done

Done in 2.7s using pnpm v10.26.1

2026-03-13T22:26:04Z info: Starting Build

> @workspace/api-server@0.0.0 build /home/runner/workspace/artifacts/api-server
> tsx ./build.ts


building server...


  dist/index.cjs  1.2mb ⚠️

⚡ Done in 229ms


> @workspace/todo-app@0.0.0 build /home/runner/workspace/artifacts/todo-app
> vite build --config vite.config.ts


vite v7.3.1 building client environment for production...

transforming...

src/components/ui/tooltip.tsx (2:0): Error when using sourcemap for reporting an error: Can't resolve original location of error.

✓ 2477 modules transformed.

rendering chunks...

computing gzip size...

dist/public/index.html                   0.67 kB │ gzip:   0.38 kB

dist/public/assets/index-DS7tNW7u.css  110.87 kB │ gzip:  17.46 kB
dist/public/assets/index-BtVZya5m.js   483.01 kB │ gzip: 155.01 kB

✓ built in 3.30s

Removed all cached metadata files

Removed 28706 files

Removed 458 packages

2026-03-13T22:26:12Z info: Pushing pid1 binary layer...
2026-03-13T22:26:13Z info: Pushing Repl layer...
2026-03-13T22:26:13Z info: Pushing hosting layer...
2026-03-13T22:26:14Z info: Created hosting layer
2026-03-13T22:26:14Z info: Created pid1 binary layer
2026-03-13T22:27:38Z info: Created Repl layer
2026-03-13T22:27:45Z info: Creating Autoscale service
2026-03-13T22:28:00Z info: upsertCloudRunService completed
2026-03-13T22:28:00Z info: Waiting for service to be ready
2026-03-13T22:28:03Z info: Deployment successful

