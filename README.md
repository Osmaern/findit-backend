# FindIt

A lost-and-found web app for USTED. Students and staff report lost and found items, search and filter the list, claim an item, and get it back. Phone numbers are verified by SMS (Arkesel).

This is a university group project. The code, tests and documents are all in this repository.

## What it does

- **Accounts:** sign up with a Ghana phone number (accepting the Terms), verify it with an SMS code, log in with a secure cookie, reset a forgotten password by SMS code.
- **Report an item:** lost or found, up to 2 photos, and an optional phone-sharing choice. A found item needs one private detail that only the real owner would know. That detail is never shown to other people.
- **Browse and search:** search by words, and filter by category, location and how recent the post is. Results load 24 at a time.
- **Possible matches:** a lost report shows found items that might be the same thing, and a found post shows lost reports that might match it.
- **Claims:** an owner claims an item by describing the private detail. The finder approves or declines. After approval, phone numbers are shared as the finder allowed, and a phone number can be tapped to call on a phone.
- **My Posts and My Claims:** see your own posts and claims, and close a post.
- **Moderation:** anyone can report a post. Moderators remove or restore posts.
- **Profile:** change name, email and password. The round picture on the dashboard shows your initials.
- **Admin overview:** site totals, all people, suspend and restore accounts.
- **Totals strip:** the dashboard shows how many items were returned and how many are still open.
- **Dark mode:** a button at the bottom right of every page switches between light and dark. It remembers your choice.

A post moves through these states: open, claim pending, returned. It can also be closed by its owner, or it can expire.

## Built with

| Part | Technology |
| --- | --- |
| Backend | Python 3.13, FastAPI, SQLAlchemy 2, Alembic |
| Database | MySQL 8.0 (port 3307) for the app, SQLite in memory for tests |
| Security | Argon2 password hashing, JWT in an httpOnly cookie, per-IP rate limits |
| SMS | Arkesel |
| Frontend | Plain HTML, CSS and JavaScript (no framework) |
| Tests | pytest (185 automated tests) |
| Checks | GitHub Actions runs the tests on every push and pull request |

## Documents

All project documents are in `docs/`: [SRS](docs/SRS.md), [UML](docs/UML.md), [design](docs/DESIGN.md), [test plan](docs/TEST_PLAN.md), [test results](docs/TEST_RESULTS.md), [risk register](docs/RISK_REGISTER.md), [sprint plan](docs/SPRINT_PLAN.md), [demo script](docs/DEMO_SCRIPT.md), [submission checklist](docs/SUBMISSION_CHECKLIST.md) and [member tasks](docs/MEMBER_TASKS.md). How the team works together is in [TEAM.md](TEAM.md).

## Set up on your computer (Windows, VS Code)

You need **Python 3.13** (not 3.14 or 3.15, some libraries are not ready for them yet), **Git**, **VS Code**, and **MySQL 8.0** on port 3307 (only needed to run the app, not to run the tests).

Open the VS Code terminal (Terminal, New Terminal) and run:

```powershell
git clone https://github.com/Osmaern/findit-backend.git
cd findit-backend
git config user.name "Your Full Name"
git config user.email "the email on your GitHub account"
py -3.13 -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
```

If PowerShell says scripts are disabled, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer **Y**, and run `venv\Scripts\activate` again. After `activate`, the line starts with `(venv)`.

## Run the tests

The tests use an in-memory database and fake values, so no real SMS is sent and MySQL is not needed. Set three values in the terminal first, then run pytest:

```powershell
$env:DATABASE_URL = "sqlite://"
$env:SECRET_KEY = "test-secret-key-that-is-at-least-32-characters-long"
$env:ARKESEL_API_KEY = "test-placeholder"
python -m pytest -q
```
Copy-Item "PATH-FROM-ABOVE" .\README.md -Force
The last line should say **185 passed**. These values last only for the current terminal window. Paste them again if you open a new terminal.

## Run the app

1. Create a MySQL database named `findit` and a user named `findit_app` with its own password.
2. Create a file named `.env` in the `findit-backend` folder with your own values. Never commit this file and never share it:

```
DATABASE_URL=mysql+pymysql://findit_app:YOUR_PASSWORD@localhost:3307/findit
SECRET_KEY=a-long-random-string-of-at-least-32-characters
ARKESEL_API_KEY=your-arkesel-key
ARKESEL_SENDER_ID=FindIt
```

3. Create the tables and start the server:

```powershell
alembic upgrade head
python -m uvicorn app.main:app --reload
```

4. Open http://127.0.0.1:8000/dashboard.html.

Run `alembic upgrade head` again after every `git pull`. New code can need new database columns, and without them the app shows a 500 error.

### Open it on a phone

Connect the phone to the same Wi-Fi as the computer (use a different device from the one sharing a hotspot). Start the server so it listens on the network:

```powershell
python -m uvicorn app.main:app --reload --host 0.0.0.0
```

Find the computer's address with `ipconfig` (the IPv4 line under Wi-Fi), and open `http://THAT-ADDRESS:8000` on the phone. If it times out, allow port 8000 through Windows Firewall:

```powershell
netsh advfirewall firewall add rule name="FindIt 8000" dir=in action=allow protocol=TCP localport=8000 profile=any
```

(Run that one in PowerShell as Administrator.)

## Make someone a moderator or admin

Roles are never changed on the website. Run this on the computer that runs the app, with the person already registered:

```powershell
python -m app.scripts.make_admin 0244123456 moderator
python -m app.scripts.make_admin 0244123456 admin
```

A moderator handles reported posts. An admin can do that too, and also opens the Admin overview.

## Project layout

| Folder | What is in it |
| --- | --- |
| `app/core` | Settings, database, password hashing, tokens, rate limiting |
| `app/models` | Database tables (one file per feature) |
| `app/schemas` | Request and response shapes, with validation |
| `app/routers` | API routes (one file per feature, added automatically) |
| `app/services` | SMS, image cleaning and possible-match scoring |
| `app/scripts` | Command-line tools for the team |
| `migrations` | Alembic database migrations |
| `frontend` | The web pages (plain HTML, CSS and JavaScript) |
| `tests` | Automated tests (run with pytest) |
| `docs` | SRS, UML, design, test plan and results, risk register, sprint plan, demo script, checklists |

## Team

| Member | Role |
| --- | --- |
| Osman Alhassan Iddrisu | [role] |
| Abdulai Mateen | [role] |
| [Name] | [role] |
| [Name] | [role] |

Fill in the roles from `docs/SPRINT_PLAN.md`.

## Contributing

Read [TEAM.md](TEAM.md). In short:

1. Take one task from `docs/MEMBER_TASKS.md`.
2. Make one branch per task: `git checkout -b task/short-name`.
3. Run `python -m pytest -q` before every commit.
4. Commit with your own name, signed off: `git commit -s -m "What you did"`.
5. Push the branch and open a pull request. Only the project manager merges it, and only when the GitHub test run shows a green tick.

Before `git add -A`, run `git status` and check that `.env`, `venv/` and `uploads/` are **not** in the list. They are in `.gitignore` and must never be committed.

## Use of AI assistance

An AI assistant (Claude, made by Anthropic) helped the team with planning, code, tests and documents. Every change was run, tested and reviewed by team members, who are responsible for what is submitted. Each member's own commits and reflection show their individual work.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `pip install` fails building PyYAML or another library | You are probably using Python 3.14 or newer. Install Python 3.13 and create the venv with `py -3.13 -m venv venv`. |
| `pip` says a certificate is not valid yet or has expired | The computer's date or time is wrong. Turn on Set time automatically in Windows settings. |
| `pytest` says database_url, secret_key or arkesel_api_key is required | Set the three `$env:` values from the Run the tests section. |
| The page opens on the computer but not on the phone | Start the server with `--host 0.0.0.0`, check the Wi-Fi, and allow port 8000 in the firewall. |
| 500 error after a `git pull` | Run `alembic upgrade head`. |
| 401 Unauthorized in the server window | You are not logged in or the login expired. Log in again. |
