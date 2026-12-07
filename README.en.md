[简体中文](README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

### Hi, I'm speruu

One person running a whole AI team.

- Running **DS Bot** on Windows: one main Bot coordinating + 7 worker Bots (code, design review, red-teaming my own work, image generation), all on the same model route
- Most of what I break sits in two areas: **model provider setup** and **plugin loading**. Whatever I learn, I write down
- I answer configuration questions in DS Bot / deepseek-harness issues and discussions under this ID

**Where I can probably help**

- Hooking DS Bot up to any OpenAI-compatible provider: the three provider lines, the `/v1` trap, where the key goes
- Debugging model id vs `contextWindow` mismatches
- Why plugin UIs don't render on 0.4.x (`dsBot.ui` vs the old `dsh.client`)

---

**The model route I use**: ModelGo, an OpenAI-compatible relay — one key for Claude / GPT / Grok / DeepSeek / Gemini.

If you want to try it, here's my referral link — I get a little credit after you sign up and top up, **your price is unchanged**; if you'd rather not use it, just delete `?aff=` from the URL:

https://console.modelgo.ai/signup?aff=KA28DST9

(invite code `KA28DST9`, $0.5 on signup, bonus on first top-up)

> Three weeks without a single outage. With this kind of third-party route I top up small and top up often — not because something is wrong with it, just habit.
