# Cleverpage for Claude

Build, publish and run client websites with Claude. Cleverpage hosts the website under its own domain, handles its forms and gives your client an editor for texts, images and news.

## What the plugin does

It adds Cleverpage's connector and one skill, `cleverpage`. The skill applies when you mention Cleverpage or a website you build or run there, and when a website or draft you built with Claude should go online or be handed to a client. Claude then works with Cleverpage's tools: it sets up the design system, builds the components, creates the pages and forms and puts finished pages on staging. It looks at a page on a desktop and a phone screen before it calls it done. Going live happens only after your explicit yes.

The plugin contains the skill, the building guide for components, design and drafts, and a `.mcp.json` that names one server, `https://app.cleverpage.ai/mcp`. It has no hooks and no scripts.

## Install

```
/plugin marketplace add cleverpage-ai/skill
/plugin install cleverpage@cleverpage
```

## Try it

```
Build a website for a physiotherapy practice with Cleverpage.
```

```
I built this website draft with Claude. Put it online with Cleverpage so that my client can change the texts.
```

```
Add a page "Team" to my Cleverpage website and put it in the menu.
```

```
Which pages of my Cleverpage website have changes that are not approved yet? Put them on staging.
```

## What the tools can change

Besides building, the tools can approve pages for the protected staging site, put a website live on its own domain and roll it back to an earlier version. They can delete pages, media, collections, collection entries, redirects and form submissions. A deleted form submission cannot be restored. They can set the password that protects staging, connect or remove a domain, pause a website for maintenance and take it offline, and they write comments under your name. Publishing, going live, rolling back, deleting pages, media, collections and submissions, domains, maintenance and taking a website offline each need the website's name once more as confirmation, and Claude asks you before using them.

## What you need

- A Cleverpage account. Creating one is free, and the sign-in page offers it.
- Claude Code. No terminal commands, no key to copy.

## How it connects

The first time Claude uses a Cleverpage tool, you sign in once: `/mcp`, then `cleverpage`, then confirm in the browser. Cleverpage asks whether Claude may work for you. The connection renews itself while you use it; you end it in your Cleverpage account under API access, or with `/mcp`.

What Claude may do follows your role in Cleverpage: an owner and a developer build, the editorial team edits pages and cannot change components.

## What it sends and fetches

Everything goes to one host, `app.cleverpage.ai`: the calls of Claude's Cleverpage tools, signed with the key from your sign-in. Your own pictures and films go into your website's media library through an upload link Claude gives you, which you open in the browser.

The plugin downloads no program and takes no instructions from a server. It makes no images, videos or audio with AI, and nothing books or pays: buying happens only through a link you open yourself.

## Troubleshooting

- **The Cleverpage tools are missing.** Run `/mcp` and check that `cleverpage` is connected; sign in if it asks.
- **A tool you read about is missing.** Claude keeps the tool list a chat began with. Start a new chat.
- **No browser opened.** `/mcp` shows the address. Open it yourself.
- **Anything else.** Open an issue at https://github.com/cleverpage-ai/skill/issues.

## Privacy and terms

- Privacy notice: https://www.cleverpage.ai/en/app-privacy
- Documentation: https://www.cleverpage.ai/en/claude
- Terms: https://www.cleverpage.ai/agb

## License

MIT
