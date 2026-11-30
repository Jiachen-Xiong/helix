# helix 个人配置 + 中文界面补丁（Jiachen-Xiong）

用户是 Vim 编辑风格（LazyVim 为标杆），日常环境 Debian 13 + niri + kitty(fish)。
本仓库只含 helix 的私人配置（`config.toml`、`themes/`）和界面汉化补丁 `zh-cn.patch`，
**helix 本体（Rust 源码）不在仓库里**，恢复时由第 2、3 步拉取官方源码再打补丁。

基线版本：helix **25.07.1**（上游 tag，commit `a05c151b`）。
已验证：Debian 13 + Rust stable 1.100 编译通过，汉化菜单/模式名/状态栏全部实测。

## 仓库内容

| 文件 | 作用 |
|---|---|
| `config.toml` | helix 配置：透明主题、bufferline、光标行、模式变色、缩进参考线 |
| `themes/transparent-mocha.toml` | 继承 catppuccin_mocha、去掉整块背景色，配合终端透明度透出壁纸 |
| `zh-cn.patch` | 界面汉化补丁（仅文案，不含逻辑改动）：space 菜单与 `:` 命令说明 305 条、typed 命令 doc 93 条、按键分组/模式标题、状态栏模式名 普通/插入/选择、选择器与常用提示 |

补丁涉及 9 个文件，全部在 `helix-term/` 与 `helix-view/`：
`commands.rs`、`commands/typed.rs`、`commands/lsp.rs`、`application.rs`、
`keymap/default.rs`、`ui/{completion,picker,statusline}.rs`、`helix-view/src/editor.rs`。

## 先决条件

- Debian/Ubuntu，可 `apt install`
- Rust 工具链（rustup，stable 即可；官方 `rust-toolchain.toml` 锁 1.82，构建时用
  `RUSTUP_TOOLCHAIN=stable` 覆盖，避免额外下载）
- gcc（运行期编译 tree-sitter grammar 用）
- 网络能访问 github.com 和 crates.io
  - 用户在中国，GitHub 需 Watt Toolkit 的 hosts 加速，否则直接拒连
- 终端建议 kitty（半透明支持好）

## 恢复步骤（全新机器，按顺序执行）

1. 装系统依赖：

   ```sh
   sudo apt install gcc git curl xz-utils
   ```

   Rust 用 rustup 装 stable（`~/.cargo/bin` 已在 PATH）。

2. 拉取官方 helix 25.07.1 源码（浅克隆，约 20MB）：

   ```sh
   git clone --depth 1 --branch 25.07.1 https://github.com/helix-editor/helix ~/Documents/helix-src
   ```

3. 克隆本配置仓库，并给源码打汉化补丁：

   ```sh
   git clone https://github.com/Jiachen-Xiong/helix ~/.config/helix
   cd ~/Documents/helix-src
   git apply ~/.config/helix/zh-cn.patch
   ```

4. 编译（约 5~10 分钟）：

   ```sh
   cd ~/Documents/helix-src
   HELIX_DISABLE_AUTO_GRAMMAR_BUILD=1 RUSTUP_TOOLCHAIN=stable cargo build --release --bin hx
   ```

   - `HELIX_DISABLE_AUTO_GRAMMAR_BUILD=1` 必须加：构建期会从 GitHub 拉几十个
     tree-sitter grammar，其中 gotmpl 的源仓库已被删除，会 panic。
     跳过拉取后，grammar 改为运行期按需编译（首次打开某种语言时自动进行，需要 gcc）。

5. 安装：官方 release 包提供运行期资源（queries/themes/已编译 grammar），
   只需把二进制换成自己编译的：

   ```sh
   curl -LO https://github.com/helix-editor/helix/releases/download/25.07.1/helix-25.07.1-x86_64-linux.tar.xz
   mkdir -p ~/.local/opt
   tar xf helix-25.07.1-x86_64-linux.tar.xz -C ~/.local/opt
   ln -sfn ~/.local/opt/helix-25.07.1-x86_64-linux ~/.local/opt/helix
   cp ~/.local/opt/helix/hx ~/.local/opt/helix/hx.orig
   cp ~/Documents/helix-src/target/release/hx ~/.local/opt/helix/hx
   ```

   建启动器（固定 runtime 路径），写入 `~/.local/bin/hx` 并 `chmod +x`：

   ```sh
   #!/bin/sh
   export HELIX_RUNTIME="$HOME/.local/opt/helix/runtime"
   exec "$HOME/.local/opt/helix/hx" "$@"
   ```

6. 终端配置（透明背景相关）：

   - kitty：`background_opacity 0.7`（本配置的主题需要它才透出壁纸）
   - tmux（如果要跑在里面）：`set -as terminal-features ",*:RGB"`，否则主题报
     "truecolor not supported" 并回退默认主题

7. 验证：

   ```sh
   hx --version     # 显示 helix 25.07.1
   hx               # 状态栏显示 普通 / 1 选区，space 菜单为中文
   ```

## 升级上游时

补丁只改文案、锁定 25.07.1。追新版本时：重新克隆新 tag → `git apply` 大概率冲突 →
按上面的 9 个文件清单重放替换（每个文件里都是字符串字面量，直接照旧文案替换即可）。
README 更新后同步修改本文件里的版本号。

## 说明

- 仓库是配置/补丁快照，已关闭 Actions 与 Dependabot，不接受依赖升级 PR。
- helix 无 i18n 框架，汉化靠源码内字符串替换；许可证沿用上游 MPL-2.0。
