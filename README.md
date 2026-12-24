# Open WebUI — context-usage ring + "No Thinking" filter

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=cybertiron&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/cybertiron)

*Nobody has bought me a coffee yet. Be the first to change that!* ☕

Two small, self-contained add-ons for [Open WebUI](https://github.com/open-webui/open-webui).
Nothing here touches the model server — they only enhance the chat UI.

The headline is a **live context-usage ring** next to the model selector — like the
usage indicator in some coding agents. It fills as the conversation grows and turns
amber/red near the limit; hover for the exact `tokens / max (%)`, click for a
User/Assistant/System/Free breakdown. It reads the **real** token count from your
backend's `/tokenize` endpoint — not an estimate.

---

## Install (2 commands)

```bash
git clone https://github.com/Cybertiron/openwebui-context-ring
python openwebui-context-ring/inject_ring.py
```

Run the injector with the **same Python that runs Open WebUI** (so it can find the
built `index.html`), then hard-refresh the page (`Ctrl+Shift+R`). That's it.

- **Idempotent** — re-running replaces the old copy. After `pip install -U open-webui`
  overwrites `index.html`, just run the injector again.
- A one-time `index.html.bak` backup is written next to the file it patches.
- The injector auto-locates Open WebUI's `index.html`; pass a path to override:
  `python inject_ring.py /path/to/open_webui/frontend/index.html`.

### Point it at your backend

`context_ring.js` defaults to an OpenAI-compatible endpoint at
`http://127.0.0.1:18020` exposing `/tokenize` (as vLLM does). Edit the `VLLM`
constant at the top of the file if yours differs, then re-run the injector.

**Requirements:** a backend with a `/tokenize` endpoint and CORS enabled for the
browser (vLLM: `--allowed-origins '["*"]'` or equivalent). The ring degrades
silently if it can't reach it — nothing else breaks.

---

## Bonus: "No Thinking" filter (`no_thinking_filter.py`)

Qwen3 "thinks" by default. This Open WebUI **filter function** injects
`chat_template_kwargs: {enable_thinking: false}` into every request so the model
answers directly (no `<think>` block) — a per-chat toggle, no server restart.

**Install:** Open WebUI → **Admin Panel → Functions → Create** → paste the file →
Save → enable it (globally or per-model).

> Whether Open WebUI forwards `chat_template_kwargs` to the backend can depend on
> version. If it doesn't take effect, disable thinking server-side instead (launch
> with a chat template whose `enable_thinking` defaults to false).

---

## Why a script and not a filter?

Open WebUI status/footer messages are transient, and a filter can't place a
persistent widget by the input box. Injecting one small `<script>` into the built
`index.html` is the only way to get a fixed, always-live ring. It hooks the chat
request, reads the active conversation branch, tokenizes it against your backend,
and redraws the SVG ring — no polling loop hammering the server, no extra process,
no dependency on any Open WebUI function.

## License

MIT — do whatever you want. See [LICENSE](LICENSE).

---

## ☕ Support

If this saved you time, consider [**buying me a coffee**](https://buymeacoffee.com/cybertiron) — it fuels more open-source tooling. Thank you!

