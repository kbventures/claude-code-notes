# Claude Code CLI Commands Reference

## Shell Commands (outside session)
- `claude` - Start interactive session
- `claude "prompt"` - Single prompt mode
- `claude -c` - Resume last conversation
- `claude --help` - Show help
- `claude auth login/logout` - Authentication
- `claude config set/list/reset` - Configuration
- `claude --model opus/sonnet/haiku` - Specify model
- `claude --yes` or `-y` - Auto-approve changes
- `claude --verbose --debug` - Debug mode
- `claude --vscode` - Open in VS Code
- `claude --output-format json` - JSON output for scripting
- `claude --agents '{"name": {...}}'` - Define custom subagents
- `claude --system-prompt "..."` - Custom system prompt
- `claude --append-system-prompt "..."` - Add to default prompt

## Slash Commands (inside session)
- `/help` - Show all available commands
- `/exit` or `/quit` - Exit session (or Ctrl+D)
- `/clear` - Clear conversation history
- `/status` - Show version and connectivity
- `/init` - Generate CLAUDE.md project context file
- `/compact` - Summarize conversation to reduce tokens
- `/context` - Show context usage visualization
- `/review` - Request code review
- `/todos` - List tracked TODO items
- `/doctor` - Run health checks
- `/add-dir` - Add additional working directories
- `/rewind` - Revert to earlier checkpoint
- `/export [filename]` - Export conversation
- `/output-style` - Configure response formatting
- `/privacy-settings` - Control data sharing
- `/model <name>` - Switch model (opus-4.5, sonnet-4.5, haiku-4.5)
- `/save` - Save conversation
- `/undo` - Undo last change
- `/reset` - Reset conversation

## In-Prompt Syntax
- `@filename` - Reference specific file
- `@./path/to/file` - Reference file with path
- `!command` - Run shell command directly
- Shift+drag files - Properly reference files (vs opening in tab)
- Control+V - Paste images (Command+V doesn't work)
- Up arrow - Navigate previous chats/sessions

## Custom Commands
- Create in `.claude/commands/` or `~/.claude/commands/`
- Will appear in `/help` output
- Can connect MCP servers for additional commands

## Config Options
- `claude config set --global preferredNotifChannel terminal_bell`
- `claude config set editor code` - Set default editor
- `claude config set workdir /path` - Set working directory
- `claude config set timeout 30` - Set timeout