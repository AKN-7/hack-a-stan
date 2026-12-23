# Production deployment

Cloudflare Workers Builds watches only `main` and deploys trywaffles.com to `hack-a-stan-2c6s-web`.
Use `pnpm run cf:build` as the build command and `pnpm run cf:deploy` as the deploy command.
Keep production secrets on the Worker. Never store server credentials in build settings or the repository.
For a local check, install dependencies using the lockfile, run the build command, then append `--dry-run` to the deploy command.

Push or merge into the production branch to publish. Check the commit on GitHub for build status. Preview builds are disabled.
