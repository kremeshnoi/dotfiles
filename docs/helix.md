# Helix

`shared/helix/` is the whole Helix config. Nix copies it to `~/.config/helix` and installs Helix with the language servers in `nix/home/helix.nix`; the Mac without Nix links it and installs the same servers from `mac/Brewfile`.

Helix picks the server for each language itself, and only the servers it picks are installed. `languages.toml` adds only what Helix has no default for, plus PHPantom for PHP: ESLint for JS/TS and Vue, and Prettier as the formatter for JS/TS, Vue and HTML/CSS/SCSS, run on every save.

The formatter is `prettier-local`, copied from `shared/helix/` to `~/.local/bin` on every machine. It walks up from the file to the nearest `node_modules/.bin/prettier` and runs it, so each project formats with its own Prettier version and config. A project without its own Prettier is left untouched: the script returns the buffer as is, instead of reformatting it with a global Prettier the project never agreed to. Python, YAML, XML, Markdown, Twig and SQL have no server: tree-sitter highlighting is enough there.

| Language | Server | Nix package | Homebrew |
|---|---|---|---|
| JS/TS | `typescript-language-server` | `typescript-language-server` | `typescript-language-server` |
| Vue | `vuels` | `vue-language-server` | `vue-language-server` |
| HTML, CSS/SCSS, ESLint | `vscode-html-language-server`, `vscode-css-language-server`, `vscode-eslint-language-server` | `vscode-langservers-extracted` | `vscode-langservers-extracted` |
| Formatter for JS/TS, Vue, HTML/CSS/SCSS | `prettier` | `prettier` | `prettier` |
| Java | `jdtls` | `jdt-language-server` | `jdtls` |
| Kotlin | `kotlin-language-server` | `kotlin-language-server` | `kotlin-language-server` |
| PHP | `phpantom_lsp` ([PHPantom](https://github.com/PHPantom-dev/phpantom_lsp)) | `nix/pkgs/phpantom.nix`, release binary | `phpantom-lsp` |
| Rust | `rust-analyzer` | `rust-analyzer-unwrapped` | `rust-analyzer` |
| Lua | `lua-language-server` | `lua-language-server` | `lua-language-server` |
| Clojure | `clojure-lsp` | `clojure-lsp` | `clojure-lsp` |
| Bash | `bash-language-server` | `bash-language-server` | `bash-language-server` |
| Nix | `nil` | `nil` | — |
| TOML | `taplo` | `taplo` | `taplo` |
| Dockerfile | `docker-langserver` | `dockerfile-language-server` | `dockerfile-language-server` |
| Compose | `docker-compose-langserver` | `docker-compose-language-service` | `docker-compose-langserver` |

`hx` is wrapped on every machine so the managed servers come first in its `PATH`, and a binary from `npm i -g` or a rustup proxy in `~/.cargo/bin` never shadows them. With Nix the wrapper is built in `nix/home/helix.nix` and the servers stay invisible to the shell. Without Nix it is `mac/helix/hx`, linked to `~/.local/bin/hx` ahead of Homebrew's `hx`: it puts `/opt/homebrew/bin` first and runs `/opt/homebrew/bin/hx`; the servers stay on the shell's `PATH` there. The flake takes `rust-analyzer-unwrapped` without the Nix `RUST_SRC_PATH`, so `rust-src` and the proc-macro server come from the active rustup toolchain. Why the servers come from the system while runtimes do not is in [ADR 0007](adr/0007-editor-tooling-vs-runtimes.md).

PHP uses PHPantom instead of the Helix default, intelephense: `shared/helix/languages.toml` defines the `phpantom` server and sets it for `php`. nixpkgs has no package, so `nix/pkgs/phpantom.nix` fetches the release binary for x86_64-linux and aarch64-darwin, patched with `autoPatchelfHook` on Linux; Homebrew has the `phpantom-lsp` formula. Both are at 0.11.1; bump the version and the hashes in `phpantom.nix` together with the formula. `phpantom_lsp init` writes a per-project `.phpantom.toml`.

`space o` copies the path of the current file to the clipboard through `helix-copy-path`, copied from `shared/helix/` to `~/.local/bin`. The script uses `pbcopy`, `wl-copy`, `clip.exe` or `xclip`, whichever exists.

| Keys | Copies | Example |
|---|---|---|
| `space o a` / `space o A` | the absolute path / with the cursor line | `/Users/me/dev/app/src/modules/pocco/pos/api/orders.ts:42` |
| `space o r` / `space o R` | the path from the root of the outermost repository, past any submodule | `src/modules/pocco/pos/api/orders.ts:42` |
| `space o s` / `space o S` | the path from the root of the innermost repository, the submodule itself | `pos/api/orders.ts:42` |

Each built-in theme has a `_transparent` variant with the background removed from the editor and the statusline, so the terminal's background shows through.
