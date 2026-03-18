# Hardcover Bookshelf Skill

Talk to your [Hardcover](https://hardcover.app) bookshelf in natural language.

- "what's on my reading list"
- "i started reading the complete maus"
- "i finished reading dune"
- "how many books did i read last year"

## Install

### skills.sh

```bash
npx skills add diwakergupta/hardcover-bookshelf
```

### ClawHub

Install from [ClawHub](https://clawhub.ai/diwakergupta/hardcover-bookshelf).

```bash
npx clawhub@latest install hardcover-bookshelf
```

### From source

```bash
git clone https://github.com/diwakergupta/hardcover-bookshelf.git
cd hardcover-bookshelf
npm install
```

## Setup

Set your Hardcover API token, including the `Bearer ` prefix exactly as shown on the [API settings page](https://hardcover.app/account/api):

```bash
export HARDCOVER_TOKEN='Bearer eyJ...'
```

## What it does

| Prompt | Action |
|--------|--------|
| "what's on my reading list" | Shows your **Want to Read** shelf |
| "i started reading \<book\>" | Marks a book as **Currently Reading** |
| "i finished reading \<book\>" | Marks a book as **Read** |
| "how many books did i read last year" | Counts books finished last calendar year |

## Development

```bash
npm install
npm test
```

## Caveats

- Hardcover's GraphQL schema has some quirks; see `references/schema-quirks.md`.
- `finish` is best-effort based on the live schema tested so far.

## License

MIT-0
