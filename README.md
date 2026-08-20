# Napkin

A skill for [Claude Code](https://claude.com/claude-code) that makes Claude explain things the way you would to a friend on the back of a napkin: plain everyday words, one concrete example, and short.

## What it does

Ask Claude what a load balancer is and you usually get four paragraphs, a bulleted list of algorithms, and the words "horizontally scalable". With this skill on, you get the version you'd actually say out loud to someone over coffee.

It kicks in when you ask for something to be explained or simplified, or when you say "napkin", "in plain English", "no jargon", "ELI5", or "keep it short". It stays out of the way when you ask for depth, rigour, or a formal write-up.

## Install

Clone into your personal skills directory:

```bash
git clone https://github.com/01sadra/napkin.git /tmp/napkin && mkdir -p ~/.claude/skills && cp -r /tmp/napkin/skills/napkin ~/.claude/skills/napkin && rm -rf /tmp/napkin
```

Or, to scope it to a single project, copy `skills/napkin` into that project's `.claude/skills/` directory instead.

Restart Claude Code and it will be picked up automatically.

## Use

Most of the time you don't invoke it — you just ask, and it triggers on its own:

```
what's a race condition?
```

To ask for it by name:

```
napkin: what's a race condition?
```

To turn it off for one answer, ask for the long version — "give me the detailed version" — and Claude drops the register and answers properly.

## What's inside

One file: `skills/napkin/SKILL.md`. It describes three things that make a napkin explanation work — plain words, a concrete example, and shortness — and then leaves the shape of the answer to judgement rather than forcing a template. Read it, fork it, tune the voice to your own.

## License

MIT — see [LICENSE](LICENSE).
