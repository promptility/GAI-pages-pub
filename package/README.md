# GAI for Sublime Text

GAI brings AI-assisted writing and code editing to Sublime Text. Draft text
under an outline, rewrite selected code, or discuss a file in a conversation
panel. You choose an OpenAI-compatible Chat Completions provider and model.
GAI sends the selection or buffer context required by the command to that
provider.

[GAI homepage](https://promptility.github.io/GAI-pages-pub/)

## Install

GAI requires **Sublime Text build 4213 or newer** with the Python 3.14 plugin
host and **Package Control 4.2.8 or newer**. Open the Command Palette with
**Ctrl+Shift+P** on Windows or Linux, or **Command+Shift+P** on macOS.

Run **Package Control: Install Package** and select **GAI** by **Promptility**
when it appears in the catalog. For a direct download, follow the
[archive installation guide](https://github.com/promptility/GAI-pages-pub/blob/main/help/INSTALLATION.md), including **Package
Control: Satisfy Libraries** after copying the archive.

## Connect a provider

1. Run **GAI: Settings** or **Preferences: GAI Settings** from the Command
   Palette.
2. In the right-hand **User** pane, paste the JSON object below into a fresh
   settings file. If you already have settings, add or update the relevant
   fields in that object.
3. Replace the API key placeholder with your provider's API key and save.
   Use a model available to your account. Keep the key in your local user
   settings.

This example uses OpenAI. For other providers, change the hostname, endpoint
path, key, and model together. The hostname can include a port. Put the path
and any required query string in `open_ai_endpoint`. GAI connects over HTTPS.

```json
{
  "oai": {
    "open_ai_base": "api.openai.com",
    "open_ai_endpoint": "/v1/chat/completions",
    "open_ai_key": "REPLACE_WITH_OPENAI_API_KEY",
    "model": "gpt-4.1-mini"
  },
  "alternates": {
    "default": ""
  }
}
```

See [provider examples](https://github.com/promptility/GAI-pages-pub/blob/main/help/PROVIDERS.md) for other connections and
[example_config.json](https://github.com/promptility/GAI-pages-pub/blob/main/example_config.json) for a fuller starting point.

## Try it

Select a small piece of text or code in a scratch buffer. Open the Command
Palette, type `GAI:`, and choose what you want to do.

| Command | Typical use | Where the answer goes |
|---|---|---|
| **GAI: Ask ...** | Ask “What does this function return?” and type a follow-up in the panel. | A Markdown conversation panel. The buffer stays intact. With no selection, Ask uses the whole buffer. |
| **GAI: Edit ...** | Select a paragraph and enter “Make this shorter and keep the technical terms.” | Replaces the selection by default. With no selection, Edit targets the whole buffer. |
| **GAI: Generate text** | Select a short outline to draft a passage from it. | Appends below the selection by default. With only a caret, it uses the buffer as context and inserts at the caret. |
| **GAI: Instruct ...** | Select a function and enter “Write a usage example for this function.” | Appends below the selection and preserves it. With only a caret, it uses the buffer as context and inserts at the caret. |
| **GAI: Combined Edit ...** | Select two related passages and ask for a single summary. | Sends the selected text together and appends one answer after the last selection. |

Use **GAI: Collapse Ask** to hide a conversation and **GAI: Show Ask** to
return to it. **GAI: Close Ask** ends it. In the Edit, Instruct, and Ask input
palettes, use the arrow keys or Tab to recall a recent prompt, then edit it
before pressing Enter.

## Work with models, requests, and shortcuts

- **Choose a model.** Configure named presets, then use **GAI: Select model
  ...** to select one for **This buffer** or **This window**. **GAI: Unset
  model ...** restores the applicable default. See [model
  selection](https://github.com/promptility/GAI-pages-pub/blob/main/CONFIGURATION.md#buffer-and-window-model-selection).
- **Keep working while requests run.** GAI runs requests in the background.
  Use **GAI: Cancel task ...** to cancel one pending request in the current
  window.
- **Compare drafts.** Use **GAI: Enable Multi Generation** for the current
  buffer and run a writing command. Use **GAI: Choose Generation ...** to
  pick an alternative. See [Multi Generation](https://github.com/promptility/GAI-pages-pub/blob/main/CONFIGURATION.md#multi-generation).
- **Use tools.** Configure HTTP functions or MCP servers for supported
  models. MCP needs a separate Python environment. See [tool setup](https://github.com/promptility/GAI-pages-pub/blob/main/help/TOOLS.md).
- **Enable shortcuts.** Shortcuts start disabled. Run **GAI: Enable
  keybindings ...** to apply the [shipped example](https://github.com/promptility/GAI-pages-pub/blob/main/GAI.sublime-keymap.example).
  Its prefix is **Ctrl+Shift+Y** on Windows or Linux and **Command+Shift+Y**
  on macOS. Use **GAI: Edit Keybindings ...** to customize a personal copy
  and Enable again to apply it. **GAI: Disable keybindings** removes the
  dedicated keymap. GAI confirms and backs up a differing active keymap
  before replacing or removing it.

## Troubleshooting and help

- **Only GAI: Settings appears.** Open **View → Show Console** for the
  configuration error. Fix the User settings and save to restore the other
  commands.
- **The provider rejects a request.** Check the key, endpoint, and model
  access. Choose a model that supports Chat Completions and the options you
  enabled.
- **A library is missing after a manual install.** Run **Package Control:
  Satisfy Libraries** and restart if prompted.

See the [configuration reference](https://github.com/promptility/GAI-pages-pub/blob/main/CONFIGURATION.md), release notes,
or [report an issue](https://github.com/promptility/GAI-issues/issues).
