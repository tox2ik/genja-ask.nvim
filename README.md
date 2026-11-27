# genja-ask.nvim

One quick question to an LLM from Neovim: a float opens, you type, a short
plain-text answer appears in the same float. Follow-ups stay in the same session.

The question goes to one of six backends (see [Backends](#backends)): Claude
Code, your Claude Code terminal, gemini, copilot, aichat or ollama.

Every question and answer is appended to `~/.claude/p-logs/nvim.log`.

## Requirements

- Neovim 0.11+
- [genja-util.nvim](https://github.com/tox2ik/genja-util.nvim) (float, text and LLM backend helpers)
- At least one backend: the `claude`, `gemini`, `copilot` or `aichat` CLI on PATH, or an ollama server.
- `rg` (ripgrep) on PATH, only to resume saved `claude-p` sessions.

## Backends

`<M-t>` in the popup cycles the backends in this order; `claude-p` is the
default. `<M-m>` cycles the backend's models and `<M-e>` its effort levels; the
first in each list is the default. The title of the popup shows the current
choice.

| Backend | Needs | Models | Effort |
|---|---|---|---|
| `claude-p` | [Claude Code](https://docs.claude.com/en/docs/claude-code) (`claude` on PATH) | haiku, sonnet, opus | low, medium, high |
| `claudefterm` | [genja-claudefterm.nvim](https://github.com/tox2ik/genja-claudefterm.nvim), and `send` in the options | opus, sonnet, haiku | low, medium, high |
| `gemini` | [Gemini CLI](https://github.com/google-gemini/gemini-cli) (`gemini` on PATH) | gemini-2.5-flash, gemini-2.5-pro | - |
| `copilot` | [GitHub Copilot CLI](https://github.com/github/copilot-cli) (`copilot` on PATH) and a Copilot plan | the CLI's default | - |
| `aichat` | [aichat](https://github.com/sigoden/aichat) (`aichat` on PATH) | its configured default | - |
| `ollama` | an [ollama](https://ollama.com) server (local by default) and `curl` | `ollama.models` | - |

- `claude-p` runs `claude --print` with a short system prompt for plain text.
  It keeps a session: follow-ups continue it, `<M-s>` saves it under a name
  like `nvim 2026.48.5-fri.1430`, `<M-r>` picks a saved one to resume.
- `claudefterm` types the question into the project's Claude Code terminal and
  submits it; the popup closes and the answer shows in that terminal. The
  model and effort only apply when that terminal starts claude. `<M-p>` sends
  there whatever the current backend is.
- `gemini`, `copilot` and `aichat` get the prompt on stdin. They keep no
  session, so a follow-up sends the earlier questions and answers along.
- `ollama` posts to an OpenAI-compatible chat completions end point; any such
  server works (LM Studio, a proxy) through `ollama.end_point`. No session,
  like the CLIs.
- `copilot` and `ollama` are untested.

## Install (lazy.nvim)

```lua
{
    'tox2ik/genja-ask.nvim',
    dependencies = { 'tox2ik/genja-util.nvim' },
    keys = {
        { '<M-?>', function() require('genja-ask').open() end, mode = { 'n', 'i', 'x' }, desc = 'Ask: popup' },
    },
    opts = {
        -- claudefterm target: how a question reaches your Claude terminal
        send = function(prompt, run)
            require('genja-claudefterm').send(prompt)
        end,
        ollama = {
            models = { 'qwen2.5-coder:7b' }, -- <M-m> list, the first is the default
            -- end_point = 'http://localhost:11434/v1/chat/completions',
            -- api_key = 'string' or function() return '...' end,
        },
    },
}
```

No keys are mapped by the plugin; map `require('genja-ask').open()` yourself.
In visual mode the selection is attached to the first question, as
`path:lines` plus the code (only from a buffer with a file).

## Options

All optional; `setup(opts)` or lazy.nvim's `opts`.

| Option | Default | Meaning |
|---|---|---|
| `send` | none | `function(prompt, run)` for the `claudefterm` backend: hand the prompt to your Claude terminal. `run` holds the popup's choices: `model`, `effort`, `cwd` (project root), `session_id`; map them to flags yourself |
| `ollama.models` | `{ 'qwen3.5:0.8b' }` | models for `<M-m>`, the first is the default |
| `ollama.end_point` | `'http://localhost:11434/v1/chat/completions'` | chat completions URL |
| `ollama.api_key` | none | a string or a function returning one; sent as `Authorization: Bearer` |

Without `send`, the `claudefterm` backend answers with an error.

With genja-claudefterm, pass the model and effort on as claude flags:

```lua
send = function(prompt, run)
    local flags = {}
    if run.model then
        vim.list_extend(flags, { '--model', run.model })
    end
    if run.effort then
        vim.list_extend(flags, { '--effort', run.effort })
    end
    require('genja-claudefterm').send(prompt, flags)
end,
```

## Keys in the popup

| Where | Key | Action |
|---|---|---|
| compose | `<C-s>`, `<M-CR>`, `<C-CR>` | send (`<C-CR>` doesn't reach Neovim through Windows Terminal) |
| compose | `<M-p>` | send to the claudefterm, whatever the target |
| compose | `<S-CR>`, `<C-j>` | newline |
| compose | `<C-p>`, `<C-n>` | history |
| compose | `<C-b>` | ask for a brief answer |
| compose | `<M-t>`, `<M-m>`, `<M-e>` | next target, model, effort |
| compose | `<M-s>`, `<M-r>` | save the session, resume a saved one |
| compose | `<Esc>`, `q` (normal) | close; the draft is kept |
| waiting | `<C-c>` | cancel |
| answer | `<CR>` | follow-up in the same session |
| answer | `y` | yank the answer |
| answer | `q`, `<Esc>` | close |

Leaving the popup window closes it too. An answer that arrives after the popup
closed is still logged.

## Lua API

`setup(opts)`, `open()` (in visual mode: with the selection).

## License

MIT
