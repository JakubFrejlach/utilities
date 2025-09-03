<div align="center">
  <img src="tmux-ai-cli-demo.gif" alt="Demo of the tmux AI CLI" width="800">
</div>

# Tmux AI CLI Integration

Quick setup for launching Claude Code and Gemini CLI sessions from within tmux using keyboard shortcuts.

## Quick Setup

### 1. Add Scripts to PATH

Make the launch scripts executable and available system-wide. Choose the method that matches your shell:

**Note:** You may need to edit the launch scripts for your shell configuration:

In `launch_claude_session`, edit this line:
```bash
core_session_command="tmux new-session -A -D -s \"${session_name}\" -c \"${initial_session_dir}\" \"zsh -c 'source ~/.zshrc; claude'\""
```

In `launch_gemini_session`, edit this line:
```bash
core_session_command="tmux new-session -A -D -s \"${session_name}\" -c \"${initial_session_dir}\" \"zsh -c 'source ~/.zshrc; gemini'\""
```

Change `zsh` to `bash` and `~/.zshrc` to `~/.bashrc` (or your preferred shell and rc file).

#### For bash/zsh users:
```bash
# Make scripts executable (if not already)
chmod +x launch_claude_session launch_gemini_session

# Add to your shell profile (~/.bashrc, ~/.zshrc, etc.)
export PATH="$PATH:/path/to/utilities/tmux/ai-integration"

# Or create symlinks in a directory already in PATH
ln -s /path/to/utilities/tmux/ai-integration/launch_claude_session ~/.local/bin/
ln -s /path/to/utilities/tmux/ai-integration/launch_gemini_session ~/.local/bin/
```

#### For fish users:
```fish
# Add to your fish config (~/.config/fish/config.fish)
set -gx PATH $PATH /path/to/utilities/tmux/ai-integration

# Or create symlinks
ln -s /path/to/utilities/tmux/ai-integration/launch_claude_session ~/.local/bin/
ln -s /path/to/utilities/tmux/ai-integration/launch_gemini_session ~/.local/bin/
```

### 2. Update Tmux Configuration

Add the key bindings to your `~/.tmux.conf`:

```bash
# prefix + j -> Spawn Gemini CLI pop-up window session
bind j run-shell "zsh -c 'launch_gemini_session \"#{pane_current_path}\"'"

# prefix + u -> Spawn Claude Code pop-up window session
bind u run-shell "zsh -c 'launch_claude_session \"#{pane_current_path}\"'"
```

**Note:** If you use a different shell as your default, replace `zsh -c` with your preferred shell (e.g., `bash -c` or `fish -c`).

### 3. Reload Tmux Configuration

```bash
tmux source-file ~/.tmux.conf
```

## Usage

Once set up, you can use these keyboard shortcuts from within any tmux session:

- **`prefix + u`** - Launch Claude Code in a popup window
- **`prefix + j`** - Launch Gemini CLI in a popup window

The popup will open at 80% width and 75% height, centered on your screen.

## How It Works

### Session Management
- Each script creates a named tmux session (`{project}-claude` or `{project}-gemini`)
- Sessions are reused if they already exist (`tmux new-session -A`)
- Session names are automatically generated based on:
  - Git repository name (if in a git repo)
  - Current directory name (if not in a git repo)
- Long names are truncated to keep sessions manageable

### Directory Context
- The popup starts in the appropriate directory:
  - Git repository root (if current directory is in a git repo)
  - Current working directory (if not in a git repo)
- This ensures the AI tools have proper context of your project

### Shell Integration
- Scripts source your shell configuration (`~/.zshrc`) before launching the AI tools
- This ensures all your aliases, functions, and environment variables are available
- Requires `claude` and `gemini` commands to be available in your PATH

### Popup Behavior
- Popups are ephemeral - they disappear when you exit the AI tool
- The underlying tmux session persists, so you can reconnect later
- Sessions are shared across all popup instances from the same project

## Requirements

- `tmux` with popup support (version 3.2+)
- `claude` command available in PATH (Claude Code CLI)
- `gemini` command available in PATH (Gemini CLI)
- `git` (optional, for repository detection)

## Customization

### Key Bindings and Shell
You can modify the key bindings in `.tmux.conf` by changing:
- `bind j` and `bind u` to your preferred keys
- `zsh -c` to your preferred shell
- Popup dimensions by editing the `popup_options` in the launch scripts

### Launch Script Shell Configuration
To use a different shell or rc file, edit the `core_session_command` lines in both launch scripts:
- In `launch_claude_session` and `launch_gemini_session`
- Change `zsh` to your preferred shell (`bash`, `fish`, etc.)
- Change `~/.zshrc` to your shell's configuration file (`~/.bashrc`, `~/.config/fish/config.fish`, etc.)
