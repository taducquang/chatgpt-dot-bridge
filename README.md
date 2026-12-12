<p align="center"><img src="page/icon.png" width="96" alt="ChatGPT Dot"></p>

# ChatGPT Dot (`chatgpt-dot-bridge`)

Use ChatGPT Dot models directly inside [Magpie](https://github.com/yetone/magpie) with your own ChatGPT (Codex) account, complete with a built-in local forwarding gateway and test console.

> Unofficial plugin, not affiliated with OpenAI — use at your own account risk. Requests consume your ChatGPT plan's Codex quota (shared 5-hour / 7-day windows with Codex).

> **Fork notice:** Maintained fork of [DaBinBinah/chatgpt-dot-bridge](https://github.com/DaBinBinah/chatgpt-dot-bridge) with an additional pre-admission fallback fix for expired ASB threads (`HTTP 400: unknown thread`) and full English README/UI.

<p align="center"><img src="docs/preview.png" width="520" alt="ChatGPT Dot preview"></p>

## Installation & Usage

```bash
magpie plugin add github:taducquang/chatgpt-dot-bridge
magpie plugin login codex-aeon
```

1. **Sign in:** Run the login command above, or open the **ChatGPT Dot** page in Magpie's sidebar and click **Sync local login** (imports `~/.codex/auth.json`) or paste your token manually.
2. **Use in Magpie:** Once signed in, select any model under the `ChatGPT Dot` provider.
3. **Use from external clients (optional):**
   - OpenAI-compatible endpoint: `http://127.0.0.1:14326/v1`
   - Anthropic-compatible endpoint: `http://127.0.0.1:14326`
   - API Key: copy the `cae_...` access key from the ChatGPT Dot page.

## Features

- Supports OpenAI (Responses & Chat Completions) and Anthropic (`/v1/messages`) APIs, tool calling, native `gpt-image-2` image generation/editing, and Fast / Ultra Fast service tiers.
- `gpt-6.3-astra` supports passing `ultra` (highest reasoning depth with automatic delegation) and `persistent` (sustained long-horizon reasoning), separate from Ultra Fast speed tier. Refresh the model list after updating; actual availability depends on Dot upstream. Other models continue to clamp both levels to `max`.
- Setting reasoning effort: use `reasoning.effort` for Responses, `reasoning_effort` for Chat Completions, and `output_config.effort` for Anthropic. `persistent` does not make the local gateway auto-resume or disable timeouts.
- Built-in test console to inspect remaining 5-hour / 7-day quota, verify model connectivity, and benchmark output speed.
- Automatic fallback to a fresh prewarmed thread when ChatGPT's ASB backend evicts an idle thread (`HTTP 400: unknown thread`).

## Security

- Listens only on `127.0.0.1:14326` and blocks external browser origins; disable the `local_proxy` option to turn off the local HTTP gateway completely.
- `/v1` requests require the `cae_...` access key from the console by default.
- Reads `~/.codex/auth.json` only when you explicitly click import, does not read Magpie's login store, and does not consume Codex's rotating refresh token.

## License

MIT
