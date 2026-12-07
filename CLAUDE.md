AGENTS.md

# Project overview

Standalone native WeChat daemon, Rust CLI (`wx`) and OpenClaw channel. Monorepo managed with pnpm workspaces and Turborepo.

## Tech stack

- **Runtime:** Node.js 24.22.1, pnpm 9.15.4
- **Native:** Rust 1.93.1 (rustfmt + clippy), Cargo workspace under `packages/native-client-rust/`
- **TypeScript:** ESM (`"type": "module"`), built with Turborepo
- **Linting/Formatting:** Biome 2.6 (spaces, double quotes, semicolons, trailing commas, LF line endings, 160-col width)
- **Desktop:** Tauri (packages/desktop/)
- **Client UI:** React (packages/client-ui/)
- **Docs site:** Astro (docs/)
- **Releases:** Changesets + GitHub Actions OIDC publishing
- **Published Rust crates:** wechat-protocol, wechat-profile, wechat-calls, wechat-media, wechat-platform

## Packages

| Package | Path |
|---|---|
| Native Rust workspace | `packages/native-client-rust/` |
| Shared TS SDK | `packages/shared/` |
| CLI launcher | `packages/cli/` |
| OpenClaw extension | `packages/openclaw-extension/` |
| Client UI (React) | `packages/client-ui/` |
| Desktop (Tauri) | `packages/desktop/` |
| Rust crate versioning | `packages/rust-crates/` |

## Common commands

```bash
pnpm install                  # install dependencies
pnpm build                    # build all packages (turbo)
pnpm typecheck                # type-check all packages
pnpm lint                     # Biome lint (TS/JS/Astro in packages/, scripts/, docs/)
pnpm format:write             # Biome format (auto-fix)
pnpm format                   # Biome format check (CI mode, fails on diff)
pnpm generate-types           # regenerate TS types from Rust contracts
pnpm interfaces               # regenerate public interface listings
pnpm code-size                # check file/line size limits
pnpm i18n check               # validate UI text / docs translations
pnpm cli                      # run local CLI build
pnpm client:dev               # dev server for client UI
pnpm client:smoke             # client UI smoke test
```

### Rust commands

```bash
cargo +1.93.1 fmt --all --manifest-path packages/native-client-rust/Cargo.toml
cargo +1.93.1 fmt --all --check --manifest-path packages/native-client-rust/Cargo.toml
cargo +1.93.1 clippy --workspace --all-targets --locked --manifest-path packages/native-client-rust/Cargo.toml -- -D warnings
cargo +1.93.1 test --workspace --locked --manifest-path packages/native-client-rust/Cargo.toml
```

### Docker

```bash
pnpm build:image              # build native image (auto platform)
pnpm build:image:amd64        # x64 image
pnpm build:image:arm64        # ARM64 image
```

## Key conventions

- Run `pnpm interfaces` and commit changes before every PR
- Run `pnpm generate-types` after changing exported Rust types
- Add a `.changeset/*.md` for user-facing or package changes
- UI text lives in `packages/client-ui/locales/en.json` — change only English
- Scratch work goes under `work/` (gitignored)
- Errors use codes from `wechat_error::codes`, not string matching
- States/kinds are enums with serde names, not string literals
- Functions must stay under ~150 lines, files under ~800 lines of non-test code
