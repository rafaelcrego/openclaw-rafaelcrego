# Sereno 🔦

Sereno is the person who used to walk the streets of Spanish towns at night, checking that everything was in order. This one is an OpenClaw agent that does the same with my work before I publish it.

I paste in a text, the words of a website or a project idea. It tells me what is wrong, what is unclear and what still needs checking, with the most important thing first. It does not know everything, and it should say so.

## Decisions

**It reviews, it does not write.** Sereno points at problems and leaves the fix to me, unless I ask for a rewrite. If it rewrote everything, the result would stop being mine. It also does not need that ability for the job I expect from it.

**It has only the permissions it needs.** The setup gave it every tool. To review a text it needs to talk to me and to read and write in its own folder. I decided to limit it to that: it keeps the messaging tools and those file tools, and the rest are off. It cannot run commands, open web pages or read files outside its folder. If a later job needs more, it gets that one thing.

This has a cost: Sereno cannot open a link. I have to paste the text.

**Its control panel is not on the internet.** It can only be reached from inside the server.

**Only four chats are public.** OpenClaw saves the last messages of past chats in `memory/`. The four files here cover its identity, its greeting and the test below. Later ones stay out, because what I show Sereno is not public yet. Keys stay out too. The `.gitignore` works as a list of what may be published: anything new is left out until it is added to the list.

## Setup

- OpenClaw on an Ubuntu server, installed and managed over SSH.
- Model: `gpt-6-luna`, through the course's LiteLLM gateway.
- Skills and chat channels were skipped at this stage.
- Three hooks are on: one saves context between chats, one logs commands and one warns when a long chat is summarised.
- It keeps running after I disconnect and comes back after a restart.

## How it got its identity

The name, the emoji and the greeting were set by talking to the agent, not by editing files. Sereno saved them itself.

At first it knew the greeting but did not use it. I asked it to open every new conversation with it, and it added that rule to `SOUL.md`.

![Sereno opens a new chat with its greeting](screenshots/chat-greeting.png)

## A real test

I gave Sereno a made-up announcement with five mistakes on purpose: a price that contradicts "free", a wrong percentage, a claim with no proof, a date on the wrong weekday and a deadline with no date.

It found all five and did not rewrite the text. It missed one of its own rules: it should ask one question, and it asked two in the same sentence.

![Sereno reviews an announcement with five planted mistakes](screenshots/review-test.png)

## Files

The root of this repository is the agent's `~/.openclaw/workspace` folder.

| File | What it holds |
|---|---|
| `IDENTITY.md` | Name, emoji, style and greeting |
| `SOUL.md` | What it does and how it behaves |
| `AGENTS.md` | General rules that come with OpenClaw |
| `USER.md` | Preferences about the user. Empty for now |
| `memory/` | Four chats: identity, greeting rule, greeting check and test |
| `screenshots/` | The greeting, the test and this repository page |

## Limits

It is an extra pair of eyes, and it can be wrong. It only sees what I paste, its own folder and its past chats. The server is small, so an answer can take a minute.
