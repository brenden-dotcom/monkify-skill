# 🐒 Monkify — a skill for Claude

**Think big. Talk small.**

![Monkify before and after](assets/before-after.png)

Monkify is a [Claude skill](https://docs.claude.com/en/docs/claude-code/skills) that makes Claude keep its full brainpower but explain the answer in dead-simple, jargon-free words — like it's talking to a smart 10-year-old (or, theoretically, a monkey 🍌). It also quietly reads past your typos so you can type fast and messy.

The key trick: **it only simplifies the *words*, never the *thinking*.** Same correct, complete answer — just said in small words.

---

## See it in action

Same question. Left is normal Claude. Right is Claude with Monkify.

> **Question:** *"explain how does HTTPS keep my password safe wen i log in to a websight"*

<table>
<tr><th>😐 Normal</th><th>🐒 Monkify</th></tr>
<tr valign="top"><td>

> When you type your password and hit "log in," HTTPS scrambles it... This happens in a step called the **TLS handshake** (TLS is the technology behind the "S" in HTTPS). The website sends your browser a *certificate*, signed by a trusted **certificate authority**... your browser and the website establish a shared secret key using asymmetric cryptography...

</td><td>

> Big idea first: HTTPS puts your password in a **locked box** before it leaves your computer. Only the website has the key.
>
> Think of mailing a secret. You lock it in a steel box. Bad guys can grab the box, but they can't open it.
>
> 1. Your computer asks the site: "Prove you are really you."
> 2. The site shows an **ID card** a trusted boss already signed — so you know it's real, not a fake.
> 3. You type your password. It turns into junk like `8x#kP2`. Snoops see only junk.
>
> No lock picture by the address? Don't type your password.

</td></tr>
</table>

Notice: the Monkify version didn't *drop* anything — fake-site check, eavesdropping, the "one catch." It's the **same answer in smaller words.** (And it never mentioned the typos in "wen" and "websight".)

---

## Install

Skills live in a folder Claude reads automatically. Drop the `monkify` folder into your skills directory.

**Mac / Linux:**
```bash
git clone https://github.com/brenden-dotcom/monkify-skill.git
cp -r monkify-skill/monkify ~/.claude/skills/
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/brenden-dotcom/monkify-skill.git
Copy-Item -Recurse monkify-skill\monkify "$env:USERPROFILE\.claude\skills\"
```

That's it. Your skills folder should now have:
```
~/.claude/skills/monkify/SKILL.md
```

Restart Claude (or start a new chat) and it'll pick the skill up.

---

## How to use it

Just ask in plain English. Any of these turn it on:

- "monkify this"
- "explain like I'm a monkey"
- "keep it simple but smart"
- "dumb it down without dumbing down the thinking"

Then ask anything. Claude does the hard thinking behind the scenes and hands you the easy-words version.

---

## What it does (and doesn't)

✅ Full reasoning depth — no shortcuts on the actual thinking
✅ Short words, short sentences, real-life pictures (boxes, pizza, filing cabinets)
✅ Keeps every fact that matters — simple ≠ incomplete
✅ Silently reads past your typos

❌ Does **not** make the answer dumber or less correct
❌ Does **not** nitpick your spelling

---

## License

MIT — free to use, change, and share. See [LICENSE](LICENSE).

---

Made by [BrandMage](https://thebrandmage.com) 🪄
