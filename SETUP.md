# 新しいマシンへのセットアップ

このリポジトリを新しいマシンに適用する手順。
`make link` はシンボリックリンクを張るだけで、リンクされる設定ファイルは外部ツールと鍵の存在を前提にしている。
そのため、リンクの前後に以下の準備が要る。
手順は依存関係の順に並べてある。

## 1. パッケージのインストール

最初に、clone と以降の手順に必要なコマンドをパッケージマネージャで入れる。
CLI ツールは `.config/mise/config.toml` にあるものを mise で一括管理するので、OS のパッケージでは入れない（手順 7）。
mise とフォントは入れ方に注意があるので別の節で扱う。

### Arch Linux

```sh
sudo pacman -S --needed git openssh gnupg zsh vim tmux make unzip curl \
  github-cli xclip wl-clipboard
```

クリップボード連携（`pbcopy`/`pbpaste` 互換関数）は、`.zshenv` が wl-copy の存在を先に調べ、なければ xclip に切り替える。
セッション種別ではなくコマンドの有無で決まるため、X11 専用のマシンでは wl-clipboard を入れず xclip だけにする。

### macOS

```sh
brew install git gnupg zsh vim tmux make unzip gh
```

`pbcopy`/`pbpaste` は OS 標準のものがそのまま使われる。

### Ubuntu / Debian

```sh
sudo apt install git openssh-client gnupg zsh vim tmux make unzip curl \
  xclip wl-clipboard
```

apt では次の点に注意する。

- **gh**：公式の apt リポジトリ（cli.github.com）から入れる
- **クリップボード**：X11 専用のマシンでは wl-clipboard を入れず xclip だけにする（前述のとおり wl-copy があると優先されるため）

## 2. SSH 鍵の作成と GitHub への登録

```sh
ssh-keygen -t ed25519 -C "$(whoami)@$(hostname)"
```

公開鍵 `~/.ssh/id_ed25519.pub` を GitHub の Settings > SSH and GPG keys に登録する。

この手順は、dotfiles に push しない場合でも省略できない。
`.gitconfig` に `https://github.com/` を `git@github.com:` へ書き換える設定があり、`make link` 後は GitHub との通信が clone や fetch を含めてすべて SSH になるためである。

鍵のファイル名は `id_ed25519` のままにしておく。
bash 側の設定が `ssh-add ~/.ssh/id_ed25519` を前提にしている。

登録できたか確認する。

```sh
ssh -T git@github.com
```

## 3. GPG 署名サブキーの発行

鍵の運用モデルは「プライマリキーは保管場所のみ、各マシンは自分専用の署名サブキー」とする。

- **プライマリキー**（`45D211D4E836F921F86C0ECA6F99A1C407AD0472`、ed25519、証明専用）：安全な保管場所にだけ置き、日常のマシンには秘密鍵を残さない。保管ファイルにはプライマリキーの秘密鍵だけを入れ、サブキーの秘密鍵を含めない。失効証明書も同じ場所に保管する
- **署名サブキー**：マシンごとにプライマリキーから発行する。コミット署名はこれで行う

`.gitconfig` の `signingkey` はプライマリキーのフィンガープリント指定なので、gpg がそのマシンにある署名サブキーを自動選択する。
マシンごとに設定を変える必要はない。
サブキーが 1 つもないと、リンク後はすべての `git commit` が失敗する。

保管してあるプライマリキーを取り込み、信頼度を設定する。
この時点では dotfiles が未リンクで `GPG_TTY` が設定されていないため、先に設定しておく。
設定がないと、サブキー発行や export での passphrase 入力（pinentry）が失敗することがある。

```sh
export GPG_TTY=$(tty)
gpg --import /path/to/primary-key.asc
gpg --edit-key 45D211D4E836F921F86C0ECA6F99A1C407AD0472
# gpg> trust → 5 (ultimate) → save
```

このマシン用の署名サブキーを発行する（有効期限 2 年の例）。

```sh
gpg --quick-add-key 45D211D4E836F921F86C0ECA6F99A1C407AD0472 ed25519 sign 2y
```

プライマリキーの秘密鍵をこのマシンから外し、サブキーの秘密鍵だけを残す。

```sh
gpg --export-secret-subkeys --armor 45D211D4E836F921F86C0ECA6F99A1C407AD0472 > /tmp/subkeys.asc
gpg --show-keys /tmp/subkeys.asc
# ssb が表示されることを確認してから先へ進む。
# export は passphrase 入力（pinentry）に失敗すると空ファイルを作るだけなので、
# 確認せずに delete すると、このマシンのサブキーの秘密鍵を失う。
gpg --delete-secret-keys 45D211D4E836F921F86C0ECA6F99A1C407AD0472
gpg --import /tmp/subkeys.asc
shred -u /tmp/subkeys.asc
gpg -K
# プライマリキーの行が `sec#` と表示されれば、プライマリキーの秘密鍵が無い状態になっている
```

他のマシンのサブキーの公開部分を GitHub から取り込む。
このマシンの keyring には他のマシンのサブキーが存在しないため、取り込まずに export した公開鍵で再登録すると、他のマシンの署名が Unverified になる。

```sh
curl -s https://github.com/drillbits.gpg | gpg --import
```

全サブキーを含む公開鍵を GitHub に登録し直す。

```sh
gpg --armor --export 45D211D4E836F921F86C0ECA6F99A1C407AD0472
```

出力を GitHub の Settings > SSH and GPG keys に登録する。
GitHub はアップロード済みの公開鍵に含まれるサブキーの署名だけを Verified にするため、サブキーを発行するたびに既存のエントリを削除して登録し直す。

マシンを手放すときは、保管してあるプライマリキーでそのマシンのサブキーを失効させ（`gpg --edit-key` → `key N` → `revkey`）、公開鍵を再登録する。

## 4. リポジトリの clone

ghq の root を `~/go/src` に設定してあるので、その配置規約に合わせて clone する。

```sh
mkdir -p ~/go/src/github.com/drillbits
cd ~/go/src/github.com/drillbits
git clone git@github.com:drillbits/dotfiles.git
cd dotfiles
```

## 5. make link

```sh
make link
```

`.??*` にマッチするファイルを `$HOME` へシンボリックリンクし、`.config` 配下の zsh、bash、wezterm、git、mise、tmux、herdr、starship の設定と `.claude` の `CLAUDE.md`・`agents`・`rules` を個別にリンクする。
Claude Code の `~/.claude/settings.json` だけはリンクせず、マシンごとの実ファイルに `.claude/settings.shared.json` をマージする。
`~/.terraform.d/plugin-cache` などの必要なディレクトリもここで作られる。

`make install` は `link` に加えて `init` を実行するが、`init` は現状 TODO の echo だけなので、実質 `make link` と同じ。

以前の Makefile はワイルドカードが `.config/zsh/.` と `..` にもマッチし、不要なリンク `~/.config/zsh/zsh` と `~/.config/.config` を作っていた。
過去に `make link` を実行したことがあるマシンでは消しておく。

```sh
rm -f ~/.config/zsh/zsh ~/.config/.config
```

以前は `~/.claude/settings.json`（と `~/.claude-accounts/*/settings.json`）もリポジトリの `.claude/settings.json` へのリンクだった。
Claude Code の書き込みでリポジトリ側が変更されたままになっているので、そのまま pull すると失敗する。
`git stash` で逃がすと、変更が追跡対象の `settings.shared.json` に適用されてしまう。
また、変更を捨てるだけではマシン固有の設定が失われる。
pull の前に、リンク先の内容をローカルの実ファイルとして残してから変更を捨てる。

```sh
sh -c 'umask 077; for f in "$HOME"/.claude/settings.json "$HOME"/.claude-accounts/*/settings.json; do [ -L "$f" ] && cp "$f" "$f.new" && mv "$f.new" "$f"; done; :'
git checkout -- .claude/settings.json
git pull
make link
```

## 6. デフォルトシェルの変更

```sh
chsh -s "$(command -v zsh)"
```

zsh のパスが `/etc/shells` に載っていることを確認しておく。
反映には再ログインが必要。

この時点では手順 7 が未完了のため、zsh の起動時に mise のエラーが表示される。
無害であり、7 を終えれば消える。

## 7. mise のインストールと CLI ツールの一括導入

`.zshrc` が `~/.local/bin/mise` をパス直指定で実行するため、公式インストーラで入れる。
パッケージマネージャ経由だと `/usr/bin/mise` に入り、この参照と一致しない。

```sh
curl https://mise.run | sh
```

グローバルに使う CLI ツールは `.config/mise/config.toml` で管理していて、`make link` で `~/.config/mise/config.toml` にリンク済み。
リンクの実体がリポジトリ内にあるため、初回は trust してからインストールする。

```sh
~/.local/bin/mise trust ~/go/src/github.com/drillbits/dotfiles/.config/mise/config.toml
~/.local/bin/mise install
```

共有ツールを増やすときは `mise use -g <tool>@latest` を実行する。
シンボリックリンク越しにリポジトリの config.toml が書き換わるので、それを commit すれば全マシンに共有される。
Terraform の plugin cache ディレクトリ（`~/.terraform.d/plugin-cache`）は `make link` が作成済み。

## 8. フォント

WezTerm の設定は CommitMono を第一候補にし、フォールバックとして Intel One Mono、Hack Nerd Font Mono、Noto Sans Mono CJK JP を指定している。
最低限、CommitMono と Hack Nerd Font と日本語表示用の Noto Sans Mono CJK JP を入れる。
eza の `--icons` 表示も Nerd Font のグリフに依存する。

- **Arch Linux**：`sudo pacman -S ttf-hack-nerd noto-fonts-cjk`。CommitMono は AUR か[公式サイト](https://commitmono.com/)から
- **macOS**：`brew install --cask font-commit-mono font-hack-nerd-font`
- **その他**：公式サイトから取得して `~/.local/share/fonts` に置き、`fc-cache -f` を実行する

## 9. tmux プラグインマネージャ（tpm）

tpm は手動で clone する必要がある。
tmux 設定は XDG レイアウト（`~/.config/tmux/tmux.conf`）なので、tpm も `~/.config/tmux/plugins/` に置く。

```sh
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

tmux を起動し、`Ctrl+t` `I` でプラグイン（tmux-resurrect、tmux-continuum）をインストールする。
prefix は `Ctrl+t` に変更してある。

旧レイアウト（`~/.tmux.conf` + `~/.tmux/plugins/`）のマシンを移行する場合は、clone の代わりに以下を実行する。
古い `~/.tmux.conf` を残すと、tmux のバージョンによって新設定が読まれなかったり（3.4 以前は最初に見つけた 1 ファイルのみ）、二重に読まれたり（3.7 以降は両方読む）するため、必ず消す。

```sh
rm -f ~/.tmux.conf
mkdir -p ~/.config/tmux
mv ~/.tmux/plugins ~/.config/tmux/plugins
```

resurrect の保存データ（`~/.tmux/resurrect`）はそのままでよい。新しい場所のプラグインもそこを優先して読むため、セッション履歴は失われない。

## 10. Vim 設定の配置

vim の設定は `.config/vim/vimrc` にあり、`make link` が `~/.config/vim/vimrc` にリンクする。
zsh から起動する vim は、`.zshrc` が `VIMINIT` でこのファイルを読み込むため、バージョンによらず同じ設定を使う。
`VIMINIT` が渡らない起動経路（GUI ランチャや sudo など）では、vim 9.1.0327 以降が XDG の場所を自分で見つけて読む。
以前 `~/.config/vim/vimrc` を手動で置いていたマシンでも、`make link` の `ln -sfn` がそのままリンクに置き換えるので追加の手順はない。

旧構成（ルートの `.vimrc` と `.vimrc.*` を `$HOME` にリンクする方式）から移行する場合は、残った symlink を消す。
`~/.vimrc.local` だけはリポジトリ管理外の実ファイルなので、消さずに新しい読み込み先へ移す。

```sh
rm -f ~/.vimrc ~/.vimrc.basic ~/.vimrc.color ~/.vimrc.moving ~/.vimrc.plugin ~/.vimrc.statusline
[ -L ~/.vim ] && rm ~/.vim
[ -f ~/.vimrc.local ] && mv ~/.vimrc.local ~/.config/vim/vimrc.local
```

`~/.vim` が symlink ではなく実ディレクトリのマシンでは、中に必要なもの（自作の ftplugin など）がないか確認してから消す。

## 11. 環境に応じて入れるもの

以下は設定側にガードがあるか、PATH の追加だけなので、使うマシンにだけ入れればよい。

- **Go**：zsh 側の PATH 追加は `~/go/bin`（GOPATH の bin）だけで、`/usr/local/go/bin` を足すのは bash 側の設定のみ。zsh で使うならパッケージマネージャの go を入れるか、公式 tarball の場合は `.zshrc.local` で PATH を足す
- **Google Cloud SDK**：`~/.local/opt/google-cloud-sdk` に展開すると `.zshrc` が PATH と補完を読み込む。なければ何も起きない
- **GitHub CLI（gh）**：`.gitconfig` の credential helper が `/usr/bin/gh` を参照する。GitHub への HTTPS 認証を使う場面があるなら `gh auth login` まで済ませておく
- **Docker、Pulumi**：環境変数と PATH の追加だけ
- **GNOME**：`make gnome-keys` で GNOME のカスタムショートカットを登録する（`Super+F9` で音声出力先を切り替える `audio-output-toggle` など）。gsettings の状態はマシンごとなので `make link` 後に GNOME のマシンで実行する。同名のエントリは上書き、手で登録した他のショートカットは触らないので、何度実行してもよい。`audio-output-toggle` は `pactl` を使うので、Ubuntu では `pulseaudio-utils` を入れておく（PipeWire 環境でも標準では入っていない。Arch は `libpulse` に含まれる）。入っていないとショートカットは何も起きずに失敗し、ユーザージャーナルに `pactl: not found` が残るだけ
- **GNOME の Dock**：`make gnome-dock` で Ubuntu Dock（Dash to Dock）を画面の下端に移す。Dock は自動的に隠れる設定で、Dock のある端にポインタを押し当てると出てくる。標準の左端のままだと、メインディスプレイの左にサブディスプレイを置いたとき、サブへポインタを動かすたびに境界で引っかかって Dock が出る。下端の先にはディスプレイがないので、これが起きない。あわせてアイコンを中央に寄せる（Dock は端いっぱいの幅のままで、アプリ一覧のボタンは右端に残る）。他の Dock の設定は変えない。何度実行してもよい
- **GNOME Shell 拡張**：`make gnome-extensions` でリポジトリの拡張を有効にする（WezTerm で Ctrl+Space の IME 切り替えが効かなくなるのを防ぐ `reset-ime-purpose@drillbits`）。拡張のファイルは `make link` がリンクする。Wayland では新しい拡張がログイン時にしか読み込まれないので、初回は実行後にログインし直す。何度実行してもよい
- **keyd**：CapsLock キーを Ctrl にする。Shift を押しながら単独で押したときだけ CapsLock になる。`make keyd` が `etc/keyd/default.conf` を sudo で `/etc/keyd/default.conf` にコピーし、keyd.service を有効にするか、設定を読み込み直させる。何度実行してもよい。keyd は Arch なら `sudo pacman -S keyd` で入れる。Ubuntu 24.04 の apt にはないので、ソースからビルドする。`sudo apt install build-essential` で C コンパイラを入れ、`ghq get rvaiya/keyd` で取得する。そのディレクトリで最新のリリースタグ（例：`git checkout v2.6.0`）に切り替えてから `make && sudo make install` を実行する（`/usr/local` に入る）。keyd は root で動いてすべてのキーボード入力を扱うので、デフォルトブランチの先頭ではなくリリース版を使う

## 12. マシンローカルの上書き

各設定は、リポジトリで追跡しないローカルファイルを末尾で読みに行く。
マシン固有の設定はこちらへ書く。

- **~/.config/zsh/.zshrc.local**：zsh の追加設定。マシン固有の PATH 追加や環境変数はここに書く
- **~/.config/mise/conf.d/*.toml**：マシン固有の mise ツール。共有の config.toml に加えて読み込まれる
- **~/.ssh/config.local**：ssh の Host 定義。リポジトリは public なので、ホスト名・IP・ユーザー名は必ずこちらへ書く。リンクされる `~/.ssh/config` は共有デフォルト（keepalive、AddKeysToAgent）だけを持ち、先頭の `Include config.local` で読み込む（ssh_config は先勝ちなので、ローカル側が共有デフォルトを上書きできる）
- **~/.config/vim/vimrc.local**：vim。vimrc の末尾で読み込まれる
- **~/.claude/settings.json**：Claude Code のユーザー設定。`make link` が共有の `.claude/settings.shared.json` をマージする実ファイルで、Claude Code 自身の書き込み（`/model` のモデル、常に許可した権限、auto mode のメモ）もここに残る。全マシンで共有したい設定は `settings.shared.json` に書く
- **~/.bash_profile.local と ~/.bashrc.local**：bash

`.gitconfig` はリンクで全マシン共通のため、マシンごとにコミットのメールアドレスや署名鍵を変える仕組みは今のところない。
必要になったら `[include]` でローカルファイルを読む対応を入れる。

## 13. 動作確認

- 新しいターミナルを開き、エラーなしで zsh が起動して starship のプロンプトが出る
- `mise ls` で config.toml のツールがすべてインストール済みになっている
- `herdr` が起動し、tmux と同じ `Ctrl+t` が prefix として効く（設定は `~/.config/herdr/config.toml` にリンク済み）
- `ls` が eza、`cat` が bat で表示され、アイコンが化けない
- `Ctrl+]` で ghq のリポジトリ切り替えが開く（fzf と ghq を使う）
- `Ctrl+R` で fzf の履歴検索が開く
- `git commit --allow-empty -m "chore: test signing"` が通り、`git log --show-signature -1` で署名を確認できる
- tmux で `Ctrl+t` `I` によりプラグインが入る
- `vim` がエラーなしで起動する
- GNOME では `Super+F9` で音声出力先が切り替わり、切り替え先のデバイス名が通知される
