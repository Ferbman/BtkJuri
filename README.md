# BtkJuri

Real-time jury voting for project presentations. A moderator opens voting for one project. Every juror's phone or laptop switches to that project right away, jurors give a score from 1 to 5, and the moderator sees the average and vote count update live.

## Problem

At a demo day, scoring on paper or with a shared spreadsheet is slow. Results only arrive after the event, and nothing stops anyone from scoring the wrong project. The jury needs one screen that always shows the project on stage and a moderator view with live results.

## How it works

```
 Admin page ──invoke StartProjectVote(id)──►  VotingHub (SignalR)  ──"VoteStarted"──►  all juror pages
 Juror page ──invoke SubmitVote(id, score)─►  VotingHub ── save to SQLite ── "VoteReceived" {avg, count} ──► admin
 Admin page ──REST /api/projects──────────►  ProjectsController (list / create / delete / scoreboard)
```

- **ASP.NET Core 8**, Razor Pages for the two screens, one API controller for project management.
- **SignalR hub** (`Hubs/VotingHub.cs`) pushes "voting started/stopped" to all clients and sends updated statistics after every vote. Clients reconnect automatically and show their connection state.
- **EF Core + SQLite.** `Project` 1–N `Vote` with cascade delete. Averages are computed in the database query. The schema is created on startup and seeded with sample projects.
- Listens on `0.0.0.0:5000`, so jurors on the same Wi-Fi can open it from their phones.

## Running

Requires the .NET 8 SDK or newer.

```bash
dotnet run
```

- Juror screen: `http://<host-ip>:5000/`
- Moderator screen: `http://<host-ip>:5000/Admin`
- Scoreboard JSON: `GET /api/projects/scoreboard`

## Status

Small project. It builds and runs. Not production ready:

- **No authentication.** Anyone who knows the `/Admin` URL can start or stop voting and delete projects, and the hub methods don't check roles.
- A juror can vote more than once for the same project. There is no juror identity or per-device limit.
- `EnsureCreated` instead of migrations.
- No tests.

The next step would be a simple jury code per event, one vote per juror per project enforced in the database (a unique index), and an admin-only policy on the hub methods.
