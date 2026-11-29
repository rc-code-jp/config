## 設定ファイルの管理

このリポジトリの設定ファイルは以下の2種類に分かれている。

### chezmoi管理（dotfiles・アプリ設定）

`home/` 以下のファイルは chezmoi によって管理されている。
`~/.config/` や `~/.zshrc` などへの変更を反映する場合は、必ず `chezmoi apply` コマンドを使用すること。
直接ファイルを書き換えてはならない。

### nix-darwin管理（システム設定・パッケージ・Homebrew）

`nix/` 以下のファイルや `flake.nix` は nix-darwin によって管理されている。
反映する場合は `sudo -H darwin-rebuild switch --flake "path:$PWD#$(scutil --get LocalHostName)"` を使用すること。

## ブラウザ操作

Codex デスクトップでブラウザ操作が必要な場合は、組み込みブラウザ（`@Browser`）を使用する。Chrome などの外部ブラウザは、ユーザーが明示的に指定した場合にのみ使用する。
組み込みブラウザが利用できない場合やエラーが出た場合も、自動で外部ブラウザに切り替えず、状況をユーザーに伝える。
