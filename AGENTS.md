# WeStarStudio (星辰工作室)

WeChat Mini Program for studio check-in, built with Taro 1.3.x + TypeScript + React.

## Cursor Cloud specific instructions

### Architecture

- **Client** (`client/`): Taro-based TypeScript/React app. Compiles to WeChat Mini Program (weapp) or H5 (web).
- **Cloud Functions** (`cloud/functions/`): 3 serverless functions (`checkIn`, `checkInRecord`, `getOpenId`) using `wx-server-sdk`, deployed via WeChat DevTools only.

### Node.js version

This project requires **Node.js 12** (v12.22.12). Taro 1.3.x and its dependencies (node-sass 4.x, babel 6 plugins) are incompatible with Node 14+. Use `nvm use 12` before running any commands.

### Key commands

| Task | Command | Working Directory |
|------|---------|-------------------|
| Install client deps | `npm install` | `client/` |
| Install cloud func deps | `npm install` | `cloud/functions/<name>/` |
| Build weapp | `npm run build:weapp` | `client/` |
| Build H5 (web) | `npm run build:h5` | `client/` |
| Dev H5 (web, watch) | `npm run dev:h5` | `client/` |
| Dev weapp (watch) | `npm run dev:weapp` | `client/` |
| Lint | `npx eslint src/ --ext .ts,.tsx` | `client/` |
| Type check | `npx tsc --noEmit` | `client/` |

### Known pre-existing issues

- **ESLint config** (`.eslintrc`): The `parserOptions.project` field references `westarstudio2/client/tsconfig.json` which is an incorrect path. All files fail ESLint parsing as a result. This is a pre-existing repo issue.
- **TypeScript errors**: Some type errors exist in third-party type definitions (`@tarojs/components`, `taro-ui`) and two unused-variable warnings in `src/pages/checkin/index.tsx`. These are pre-existing.

### Testing limitations

- Full end-to-end testing requires **WeChat DevTools** (GUI, macOS/Windows only) — not available in headless Linux.
- Cloud functions depend on `wx-server-sdk` which only runs in WeChat Cloud environment.
- The **H5 build** (`npm run dev:h5`) serves a web version on port **10086** that can be used to verify UI rendering and navigation in a browser, but WeChat-specific APIs (cloud DB, WiFi, auth) will not function.
- No automated test suite exists in this repository.
