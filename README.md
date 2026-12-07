# Loojio: station training for restaurant kitchens

Final Project for CEN 4010, Principles of Software Engineering. Author: Joshua Lookshin.

Loojio is a restaurant platform I built and run at [loojio.com](https://loojio.com). This repository documents one capability of it: **a station training record for new hires**, with an AI assistant whose work a manager approves.

![Architecture](docs/diagrams/architecture.svg)

*Station training in Loojio, drawn on the Case and Workflow Intelligence architecture from the course guide.*

## The problem

In the kitchen I work in, we hired eight people in three months and kept two. New hires were put on stations from a chef's memory, and then judged on how fast they learned, with no record of what they had been taught.

## What Loojio does about it

- **A game for each station.** A new hire practices a station in its game before working it. The pizza game covers the pizza station, the garnish game covers the expo line, and the bar game covers the bar. A stove game (pasta station) and a host game are in progress.
- **A record nobody has to write.** Loojio stores every session and answer. A manager opens a person and sees sessions, time, accuracy and what they miss most, per station.
- **Training assigned by role.** A person who gains a role receives that role's curriculum, with due dates and reminders.
- **Liz, an AI assistant.** Liz reads a menu and drafts recipe cards, quizzes and curriculums. Nothing she drafts reaches staff until a manager approves it. She also answers questions about training results.

## Try it

1. Go to [demo.loojio.com](https://demo.loojio.com). No sign-up is needed. The demo resets every night.
2. Choose **Try a demo restaurant**, then **Demo Italian Restaurant**, then **Owner**.
3. Open **Management**, then **Assign Training** to see curriculums by role.
4. Open **Training statistics**, then a person, to see their record per station game.
5. Sign in as the **Employee** and open **Training** to play a station game in Learning mode.

The AI tier of Liz is switched on at loojio.com and off on the demo. On the demo, Liz answers from her built-in help.

## Screenshots

| | |
|---|---|
| ![Training home](docs/screenshots/training-home.png) | ![Pizza station game](docs/screenshots/pizza-station.png) |
| Training home: what a person has been assigned | The pizza station game |
| ![Games set-up](docs/screenshots/manage-games.png) | ![Results](docs/screenshots/results.png) |
| A manager chooses which games the restaurant uses | Results a manager can read |

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor Manager
    participant Liz as Liz (AI assistant)
    participant Model as Model provider
    participant Review as Draft review
    participant Assign as Assign Training
    actor Hire as New hire
    participant Game as Station game
    participant Stats as Training statistics

    Manager->>Liz: Gives the menu and asks for set-up
    Liz->>Model: The request and the tool list
    Model-->>Liz: Tool calls: save cards
    Liz->>Review: Cards saved as drafts
    Manager->>Review: Approves each card and confirms its allergens
    Review-->>Game: Approved cards are dealt by the station games
    Manager->>Assign: Publishes a curriculum and gives it to a role
    Assign-->>Hire: The curriculum is assigned when they join the role
    Hire->>Game: Practices the station in Learning mode
    Game->>Stats: Every session and answer is recorded
    Manager->>Stats: Opens the person before putting them on a station
    Stats-->>Manager: Sessions, time, accuracy and misses per station
```

A draft made by Liz has four states, and none of them changes without a manager:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Pending: Liz saves a draft
    Pending --> Approved: A manager approves it
    Pending --> Discarded: A manager discards it
    Approved --> Undone: A manager undoes the approval
```

## Built with

Next.js, React, TypeScript, Tailwind, Prisma with SQLite, zod and Vitest. It runs on Cloudflare Workers. Liz uses Claude models through thirteen fixed tools.

## Source code and running it

Loojio is a commercial product owned by Loojio LLC, so its source code is in a private repository, `GooberJellyJosh/Loojio`. Graders can ask me for read access. With access:

```bash
npm install
```

```bash
npx prisma migrate dev
```

```bash
npm run dev
```

```bash
npm test
```

Without access, the demo site above is the running prototype.

## Validation

| Evidence | Result |
|---|---|
| Unit and component tests (Vitest) | 10,140 passed across 744 test files, recorded December 6, 2026 |
| Liz tool checks (`npm run gate:liz`) | 38 pass, recorded December 3 |
| Liz agent checks (`npm run gate:liz:agent`) | 41 pass, recorded December 3 |
| Liz connector checks (`npm run gate:liz:connector`) | 21 pass, recorded December 3 |
| Training statistics on the demo | 19 people, 2 overdue, 1,672 answers at 78% accuracy, observed December 6 |

## Known limitations

- A game record shows that a person practiced a station. It does not show that a chef trained them on the real line.
- Nothing flags a shift when the person has no record for that station. A manager has to look.
- A chef's sign-off for a station is not built.
- The stove and host games are still in progress.
- The demo data is invented.

## AI assistance

I used GenAI (Claude) to assist with coding and debugging while building Loojio, and to help draft and edit the project report and its figures.

## License

See [LICENSE](LICENSE). The documentation here may be read for grading and review. Loojio itself is proprietary.
