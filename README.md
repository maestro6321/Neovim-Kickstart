# Neovim Kickstart Configuration

A powerful, batteries-included Neovim setup built upon the solid foundation of [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim). This configuration is designed to provide a modern, IDE-like experience straight out of the box, with minimal manual setup required.

![Neovim IDE Screenshot](./screenshot.png) <!-- (Consider adding a screenshot later) -->

## ✨ Features

- **🦀 Full LSP Support:** Auto-configured for a wide array of languages (Rust, Go, Python, Typescript, Lua, etc.) with `mason.nvim` and `mason-lspconfig.nvim`.
- **⚡ Fast Plugin Loader:** Uses `lazy.nvim` for efficient and lazy-loaded plugin management.
- **🧠 Intelligent Completion:** Powered by `nvim-cmp` with snippets and LSP-based suggestions.
- **🎨 Enhanced UI:** A clean, modern interface with a statusline (`lualine.nvim`), file tree (`nvim-tree.lua`), and beautiful syntax highlighting (`nvim-treesitter`).
- **🤖 AI Pair Programming:** Integrated with `Copilot` or `Codeium` for AI-assisted coding. (If applicable)
- **🔧 Built-in Utilities:** File searching (`telescope.nvim`), git integration (`gitsigns.nvim`), formatting (`conform.nvim`), linting (`nvim-lint`), and debugging (`nvim-dap`).
- **⌨️ Supercharged Keymaps:** Intuitive, mnemonics-based keybindings for maximum productivity.

## 🚀 Quick Start

### Prerequisites
- **Neovim (>= 0.9.0)**: The configuration requires a recent version.
- **Git:** To clone the repository.
- A **C compiler** (e.g., `gcc` on Linux, `clang` on macOS, or `MSVC` on Windows) and `unzip` for some language servers.

### Installation (Fresh Install Recommended)

1. **Backup your old config (if it exists):**
   ```bash
   mv ~/.config/nvim ~/.config/nvim.bak
   mv ~/.local/share/nvim ~/.local/share/nvim.bak
   ```

2. **Install Neovim**

   #### Linux (Ubuntu/Debian)
   ```bash
   # Remove old versions
   sudo apt remove --purge neovim neovim-runtime
   sudo apt autoremove

   # Install the latest stable version
   sudo add-apt-repository ppa:neovim-ppa/stable -y
   sudo apt update
   sudo apt install neovim
   ```

   #### macOS
   ```bash
   # Install via Homebrew
   brew install neovim

   # Verify installation
   nvim --version
   ```

   #### Windows
   ```powershell
   # Install via Winget
   winget install Neovim.Neovim

   # Alternatively, download the latest release from https://github.com/neovim/neovim/releases
   # Extract and add nvim to your PATH environment variable
   ```

3. **Install Dependencies**
   - **Linux:** Install `build-essential` and `unzip`:
     ```bash
     sudo apt install build-essential unzip
     ```
   - **macOS:** Ensure Xcode Command Line Tools are installed:
     ```bash
     xcode-select --install
     ```
     Install `unzip` via Homebrew:
     ```bash
     brew install unzip
     ```
   - **Windows:** Install a C compiler like MinGW or MSVC (via Visual Studio Build Tools):
     ```powershell
     winget install mingw-w64
     ```
     Install `unzip` via Chocolatey or manually.

4. **Clone the Configuration:**
   ```bash
   git clone https://github.com/maestro6321/Neovim-Kickstart ~/.config/nvim
   ```

5. **Launch Neovim and let it set itself up:**
   ```bash
   nvim
   ```
   Upon first launch, `lazy.nvim` will automatically install all configured plugins. This may take a few minutes. Restart Neovim after the installation is complete.

## ⌨️ Key Bindings

This configuration uses `<leader>` as the prefix key (default: `\`).

### Core Navigation & UI
| Keymap               | Mode | Action                              |
| -------------------- | ---- | ----------------------------------- |
| `<C-h/j/k/l>`        | n    | Navigate between split windows      |
| `<leader>e`          | n    | Toggle file explorer (NvimTree)     |
| `<leader>sf`         | n    | Find Files (Telescope)              |
| `<leader>sg`         | n    | Live Grep (Telescope)               |
| `<leader>sb`         | n    | List open Buffers (Telescope)       |
| `<leader>sh`         | n    | Search Help (Telescope)             |

### LSP & Code Actions
| Keymap               | Mode | Action                              |
| -------------------- | ---- | ----------------------------------- |
| `gd`                 | n    | Go to definition                    |
| `gD`                 | n    | Go to declaration                   |
| `gr`                 | n    | Show references                     |
| `gi`                 | n    | Go to implementation                |
| `K`                  | n    | Show documentation hover            |
| `<leader>ca`         | n    | Code action                         |
| `<leader>rn`         | n    | Rename symbol                       |
| `<leader>fm`         | n    | Format file                         |

### Other Useful Bindings
| Keymap               | Mode | Action                              |
| -------------------- | ---- | ----------------------------------- |
| `<leader>u`          | n    | Toggle undotree                     |
| `<leader>cf`         | n    | Toggle autoformat (conform)         |

*(See the `init.lua` file for a complete list of keymaps.)*

## ⚙️ Customization

This config is designed to be extended. The structure is based on Kickstart, so it's easy to add your own plugins and settings.

### Adding a New Plugin

1. Open the main config file: `nvim ~/.config/nvim/init.lua`
2. Find the `plugins` section or the `spec` table for `lazy.nvim`.
3. Add your plugin in the same format as the others. For example:
   ```lua
   {
       "username/plugin-name",
       config = function()
           -- Setup code here
       end,
   }
   ```
4. Save the file, run `:Lazy sync` from within Neovim.

### Changing Options

Most settings (like line numbers, tab stops, etc.) are defined in the `settings` section of `init.lua`. Modify them to your preference.

### Language Server Setup

Most common LSPs are auto-installed via `mason-lspconfig`. To ensure a specific server is installed and setup:

1. Check if it's already in the `servers` list in the LSP configuration section.
2. If not, add it to the list. The available servers can be seen with `:Mason` and the list of ensure_installed servers.

## 🐛 Troubleshooting

- **`Treesitter` highlights don't work:** Run `:TSUpdate` to ensure parsers are installed.
- **LSP doesn't start:** Run `:Mason` to ensure the required language server is installed. Check `:LspInfo` for running servers.
- **Plugin installation issues:** Run `:Lazy sync` to re-sync and install plugins.
- **Weird behavior after update:** Run `:Lazy update` to update all plugins. Sometimes a clean install (`rm -rf ~/.local/share/nvim`) is needed if there are breaking changes.

## 📚 Learn More

- [Kickstart.nvim Documentation](https://github.com/nvim-lua/kickstart.nvim)
- [Neovim Documentation](https://neovim.io/doc/)
- [Lazy.nvim Wiki](https://github.com/folke/lazy.nvim)

## 🤝 Contributing

Feel free to fork this repository and adapt it to your own needs. If you have a great improvement, pull requests are welcome!

---

**Happy Coding!** 🚀