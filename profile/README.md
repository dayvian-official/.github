<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dayvian-official/.github/main/profile/images/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/dayvian-official/.github/main/profile/images/logo-light.svg" width="240" alt="Dayvian">
</picture>

### Self-hosted mail, calendar and teamwork for your team

Dayvian brings mail, calendars, contacts, chat, calls, notes, tasks and automations into one web workspace that runs on servers you control.

**Status:** in a private pilot that handles real mail. There is no release to install yet.

[Website](https://dayvian.com/) · [Try the preview](https://dayvian.com/preview/) · [Documentation](https://dayvian.com/docs/) · [LinkedIn](https://www.linkedin.com/company/dayvian)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dayvian-official/.github/main/profile/images/workspace-dark.png">
  <img src="https://raw.githubusercontent.com/dayvian-official/.github/main/profile/images/workspace-light.png" alt="The Dayvian inbox: folders on the left, a list of messages, and an open message">
</picture>

<sub>The product, with made-up people and messages.</sub>

### What we are building

| Part | What it does |
|---|---|
| **Web** | The workspace and administration, in the browser |
| **Mail engine** | Our own Go server for mail, calendars, contacts, search and delivery |
| **Identity** | Passkeys on each of your devices, single sign-on and your existing OpenID Connect provider |
| **Chat** | One to one, groups, and teams with channels, with audio and video calls. The admin pages cannot open a chat |
| **Notes** | Notebooks for a person and for a team |
| **Tasks** | Ask somebody for something, or keep a list for yourself |
| **Automation** | When something happens, do this: across calendar, tasks, notes and more |
| **App** | Mail, calendar, contacts and notes on a phone, Android first. No download yet |

Each app is a service of its own, with its own data and its own switch. An installation runs only what it needs.

### Roadmap

1. **Mail, calendar, contacts and identity.** In the pilot. An independent security review comes before a public release.
2. **Chat, calls, notes and tasks.** In the pilot, with calls in the browser.
3. **Automation.** The first automations are in the pilot. Mail rules and webhooks come next.
4. **Phones.** Android is in progress. iPhone and iPad come after.
5. **Optional AI.** With a model the operator chooses. Later.

### Open source

[**jmap**](https://github.com/dayvian-official/jmap) is our Go library for adding [JMAP](https://jmap.io) to a server that has its own storage. It is in early development, under the Apache 2.0 licence.

---

Dayvian is a product of ProjectSource, KvK number 86758268. Apart from the open source library above, the source code is proprietary and is not public.
