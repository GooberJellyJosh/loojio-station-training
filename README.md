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

These show the demo restaurant's sample data. Every name in them is invented.

### The station games

Each game is one station. A new hire practices here before working the real one, and every answer is recorded.

<table>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/13-game-pizza.png" alt="Pizza-matic, the pizza station game"><br><b>Pizza-matic</b> · pizza station</td>
    <td width="50%"><img width="390" src="docs/screenshots/14-game-garnish.png" alt="Garnish Game, the expo line game"><br><b>Garnish Game</b> · expo line</td>
  </tr>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/15-game-bar.png" alt="Bar Trainer, the bar game"><br><b>Bar Trainer</b> · bar</td>
    <td width="50%"><img width="390" src="docs/screenshots/16-game-pasta.png" alt="Pasta Station, the stove game"><br><b>Pasta Station</b> · the stove game for the pasta station, in progress</td>
  </tr>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/17-game-host.png" alt="Host Rush, the host stand game"><br><b>Host Rush</b> · host stand, in progress</td>
    <td width="50%"><img width="390" src="docs/screenshots/18-game-food-truck.png" alt="Food Truck, the plating game"><br><b>Food Truck</b> · building each plate to order</td>
  </tr>
</table>

### The training record

What a manager or chef reads before putting someone on a station.

<table>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/04-training-statistics.png" alt="Training statistics for the team"><br><b>Training statistics</b> · the whole team: finished, overdue, practice time</td>
    <td width="50%"><img width="390" src="docs/screenshots/05-person-record.png" alt="One person's training record"><br><b>One person</b> · what they were assigned and how much they practiced</td>
  </tr>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/06-person-practice-by-game.png" alt="One person's practice in each station game"><br><b>Practice by station game</b> · sessions, time and accuracy for each game</td>
    <td width="50%"><img width="390" src="docs/screenshots/07-results.png" alt="Results for curriculums and quizzes"><br><b>Results</b> · who has finished each curriculum and quiz</td>
  </tr>
</table>

### Assigning training

<table>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/02-assign-training.png" alt="Assign Training by role"><br><b>Assign Training</b> · a role's curriculums go to everyone who holds the role</td>
    <td width="50%"><img width="390" src="docs/screenshots/03-curriculums.png" alt="The list of curriculums"><br><b>Curriculums</b> · an ordered list of courses, quizzes and station games per role</td>
  </tr>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/08-manage-games.png" alt="Setting up the games"><br><b>Games set-up</b> · a manager chooses the games and the dishes each one deals</td>
    <td width="50%"><img width="390" src="docs/screenshots/01-management-home.png" alt="The Management page"><br><b>Management</b> · training this week, and who is overdue</td>
  </tr>
</table>

### Liz, the AI assistant

<table>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/09-liz-drafts.png" alt="The page where a manager reviews Liz's drafts"><br><b>Liz's drafts</b> · nothing an AI writes reaches staff until a manager approves it here</td>
    <td width="50%"><img width="390" src="docs/screenshots/10-liz-panel.png" alt="Liz's help panel"><br><b>Liz</b> · answers how-to questions from inside the app</td>
  </tr>
</table>

### What staff see

<table>
  <tr>
    <td width="50%"><img width="390" src="docs/screenshots/11-training-home.png" alt="A person's Training home"><br><b>Training home</b> · what is assigned to you and what to practice</td>
    <td width="50%"><img width="390" src="docs/screenshots/12-games-menu.png" alt="The games menu"><br><b>Games</b> · Learning mode and the mini games</td>
  </tr>
</table>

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
