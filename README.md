<h1 align="center">DataForge</h1>
<p align="center"><em>A home for data science competitions, datasets and notebooks at the University of Ghana.</em></p>

<p align="center">
  <a href="https://vps-xfmi.tail6c12fa.ts.net:8443/site/login"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#demo-accounts">Demo accounts</a>
</p>

<p align="center">
  <img src="docs/screenshots/competitions.png" alt="DataForge — competitions page" width="860">
</p>

---

## The problem

Data science at the university was happening, just not in one place. A hackathon would be announced in a WhatsApp group, a challenge would go out on a department flyer, and a useful dataset would sit on someone's laptop until it was shared by hand. If you weren't in the right group at the right time, you missed it.

For the people running these events it wasn't much better. A lecturer who wanted to set a class challenge had to collect submissions by email, mark them by hand and keep the rankings in a spreadsheet. There was no shared record of who took part, who won, or what work came out of it.

Platforms like Kaggle solve this for the world, but they aren't built around one university. Anyone can join, events aren't tied to courses or lecturers, and there's no way to know that the person on the leaderboard is actually one of our students.

## Why it was worth solving

Competitions are one of the best ways to learn data science: you get a real problem, real data, and immediate feedback on how good your solution is. If students can't find those opportunities, they don't take part. If lecturers can't run them without hours of admin, they don't set them. And if results can't be trusted, they don't mean anything on a CV or in a class.

So the goal was simple to say and harder to build: **one trusted place where University of Ghana students find, join and compete, and where every result can be traced back to a real, verified student.**

## How we built it

### Everything is a post

The first decision shaped everything else. A competition, a hackathon, a dataset, a notebook and a discussion all have the same basic life: someone creates them, they may need approval, people vote on them and link them to each other. So underneath, DataForge is built like a blog. Every item is a *post* with a type, and each type adds its own details in a separate table. That kept the core small and meant features like voting, approval history and linking worked everywhere at once.

### Making sure people are who they say they are

We only let people sign up with a University of Ghana email: `@st.ug.edu.gh` for students and `@ug.edu.gh` for staff. Everyone has to confirm their email before they can log in.

But we noticed that an email address on its own isn't proof of who someone is. You can't get a UG email without being part of the university, but someone could still be using a friend's account, or have access to a mailbox that isn't theirs. Since competitions have winners and datasets carry someone's name, we wanted every action on the platform to be tied to a real student ID.

So we added a second layer. Students submit their **student ID** and their **proof of registration** (the document every student can download from MIS). A lecturer reviews it and approves or rejects it. Until a student is verified, they can browse everything but can't create or join competitions, teams, datasets or notebooks. Once they are, everything they do (every submission, every dataset, every team they join) is linked to that ID and can be traced.

The university's real verification process involves more steps and more offices than we could reproduce. What's here is a simplified version of that approval process, but it keeps the important part: a real person checks a real document before anyone can take part.

### Who does what

Staff accounts become **moderators** automatically. Moderators are the lecturers: they verify students, approve competitions before they go live, and verify datasets and notebooks. **Admins** can do everything a moderator can, and are the only ones who can change someone's role, from a Users & Roles page.

Competitions need approval before they're published because they're a promise to other students: a deadline, a prize, a fair set of rules. Datasets and notebooks can be published straight away, marked as *unverified*, or sent to a moderator to be verified first.

### Keeping competitions fair

A leaderboard is only worth something if the rules can't move under people's feet. So once anyone has registered for a competition, the organiser can no longer change the scoring metric, who can enter, the team sizes or the daily submission limit. Deadlines can only be moved later, never earlier. After the first submission is scored, the answer key is locked too.

Competitions can run in one of two ways. In the simple mode, people register and submit at any time until the deadline. In the sequential mode, registration closes first and submissions open afterwards, with at least a day between the two, so everyone starts at the same moment.

Submissions are scored automatically against a hidden answer key, using **accuracy** or **RMSE**, and ranked on a live leaderboard. If two entries tie, the one submitted first wins.

### Teams that behave like real teams

Teams exist on their own, not inside a single competition, so a group of friends can stay together across several events. Nobody is added to a team without agreeing to it: an owner invites you, or you ask to join and the owner approves.

When a team enters a competition, the owner picks which members are on the line-up. One person can only be in one entry per competition, either on their own or with one team, so nobody can win twice. Once a team makes its first submission, its line-up is locked, and members on a locked line-up can't walk away mid-competition. If an owner wants to leave, they hand ownership to someone else first. When the last member leaves, the team isn't deleted; it moves to *Past Teams*, so its history stays.

### Other security choices

- Sessions end after 10 minutes of inactivity.
- Password reset links expire after an hour and can only be used once.
- Actions like joining a team, approving a request or withdrawing from a competition only work as form submissions, never as plain links someone could trick you into clicking.
- Uploaded files are only served from the uploads folder, so a crafted link can't read anything else on the server.
- Email goes out through the Brevo API over HTTPS, because the server's host blocks outgoing mail ports. The API key lives in a config file that is never committed.

## Features

**For students**
- Browse competitions and hackathons in a list or a card grid, filtered by type, status and reward.
- Register on your own or with a team, upload a CSV and see your score straight away.
- See live leaderboards that show whether each entry is a person or a team.
- Create teams, invite people or ask to join, choose line-ups and track your team's results.
- Publish datasets (CSV files are previewed in the browser) and Jupyter notebooks (`.ipynb`, shown with code, notes and outputs).
- Link notebooks and datasets to a competition or a topic, and upvote other people's work.
- A personal dashboard with your competitions, teams, wins and top-10% finishes.
- A notifications page for approvals, with a count on the bell.

**For lecturers (moderators)**
- Create and run competitions with your own data, metric, deadlines, team sizes and reward.
- Approve or reject competitions, datasets and notebooks.
- Review student ID verification requests, with the proof of registration document.

**For admins**
- Everything above, plus a Users & Roles page to make people students, moderators or admins.

**Everyone**
- Light and dark mode, switchable from every page, including sign-in and sign-up.

## Screenshots

| | |
|---|---|
| <img src="docs/screenshots/dashboard.png" alt="Dashboard" width="420"> | <img src="docs/screenshots/competition.png" alt="A competition page" width="420"> |
| **Dashboard** — your competitions, teams and results at a glance | **A competition** — rules, timeline and how to enter |
| <img src="docs/screenshots/leaderboard.png" alt="Leaderboard" width="420"> | <img src="docs/screenshots/team.png" alt="Team page" width="420"> |
| **Leaderboard** — people and teams ranked by score | **Team page** — members, requests, line-ups and stats |
| <img src="docs/screenshots/dataset.png" alt="Dataset page" width="420"> | <img src="docs/screenshots/notebook.png" alt="Notebook page" width="420"> |
| **Dataset** — preview, details and linked notebooks | **Notebook** — a real `.ipynb`, rendered |
| <img src="docs/screenshots/approvals.png" alt="Approvals page" width="420"> | <img src="docs/screenshots/light-mode.png" alt="Light mode" width="420"> |
| **Approvals** — what lecturers review | **Light mode** |

## Built with

- **Yii2** (PHP 8.2+), Bootstrap 5
- **Microsoft SQL Server**
- Yii RBAC for roles and permissions
- Symfony Mailer with the Brevo API for email
- Hosted on IIS on a Windows server

## Getting started

### Requirements
- PHP 8.2+ with the `pdo_sqlsrv` extension
- Composer
- Microsoft SQL Server

### 1. Install
```bash
git clone https://github.com/VanessaAttaFynn/DataForge.git
cd DataForge
composer install
```

### 2. Configure
Create a database, then set your connection in `config/db.php`:
```php
'dsn'      => 'sqlsrv:Server=localhost;Database=DataForge_DB',
'username' => 'your_db_user',
'password' => 'your_db_password',
```

Create `config/mail-local.php` (it is ignored by git):
```php
<?php
return [
    'username'      => 'noreply@example.com',   // the From address
    'brevo_api_key' => 'your-brevo-api-key',
];
```

Set a random `cookieValidationKey` in `config/web.php`.

### 3. Set up the database and roles
```bash
php yii migrate                          # tables + roles (student, moderator, admin)
php yii rbac/make-admin you@ug.edu.gh    # make your account an admin
```

### 4. Run
```bash
php yii serve
```
Then open <http://localhost:8080>.

## Demo data

To see the platform with some life in it:

```bash
php yii seed/demo    # 10 users, 3 teams, 4 competitions, datasets, notebooks, submissions
php yii seed/more    # 5 more users, 1 more team, 3 more competitions, more datasets and notebooks
php yii seed/clean   # removes all demo data and files, leaving real accounts untouched
```

### Demo accounts

Every demo account uses the password **`password@123`**.

| Username | Role |
|---|---|
| `kwesi_mensah`, `efua_asante`, `nana_agyeman` | Lecturers (moderators) |
| `ama_owusu`, `kojo_boateng`, `abena_darko`, `yaw_osei`, `akosua_frimpong`, `kwame_adjei`, `adwoa_sarpong`, `kobby_ansah`, `esi_appiah`, `fiifi_quaye`, `selasi_tetteh`, `naa_lamptey` | Verified students |

## Project structure

```
components/   scoring, leaderboards, entries, notebook rendering
controllers/  competitions, datasets, notebooks, teams, approvals, users, notifications
models/       ActiveRecord models (Post, Competition, Dataset, Team, …)
migrations/   database schema and role setup
commands/     console tools (make-admin, demo data)
views/        page templates
```

## Author

**Vanessa Atta-Fynn** · [GitHub](https://github.com/VanessaAttaFynn)
