# @afcms/everything

Inspired by [antfu/everything](https://github.com/antfu/everything), provide a static build of [antfu/node-modules-inspector](https://github.com/antfu/node-modules-inspector).

To update dependencies and refresh the lockfile, run:

```bash
pnpx npm-check-updates@latest --interactive --deep --install never && rm -rf pnpm-lock.yaml **/node_modules && pnpm install
```
