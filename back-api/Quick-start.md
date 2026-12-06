# Backend quick start

Tested on Windows 11. Run commands from the repository root unless a step says otherwise.

## Python environment

The repository already includes `.venv`. Activate it from the root:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r back-api\requirements.txt
```

If `.venv` is missing, create it first:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r back-api\requirements.txt
```

## Initialize a throwaway or dev database

Database initialization and imports mutate SQLite state. To rebuild the local development database, obtain approval first:

```powershell
cd back-api
..\.venv\Scripts\python.exe reset_db.py
# Confirm y only for an intentional destructive reset.
..\.venv\Scripts\python.exe init_db.py
..\.venv\Scripts\python.exe import_vehicles.py --random-auction
```

Do not run `reset_db.py` from automation or CI.

## Start the API

```powershell
cd back-api
..\.venv\Scripts\python.exe -m flask --app app run --debug --port 5000
```

Before starting Flask, check for an existing listener:

```powershell
Get-NetTCPConnection -LocalPort 5000 -State Listen
```

Stop stale processes only after identifying their PIDs:

```powershell
Stop-Process -Id <pid> -Force
```

## Start the frontend

From a separate terminal:

```powershell
cd front-client
npm ci
npm run dev
```

## Verification

Use the safe throwaway Flask-test verification:

```powershell
cd back-api
..\.venv\Scripts\python.exe verify\verify_api.py
```

For verification scripts, schema assumptions, and destructive reset rules, read [verify/AGENTS.md](verify/AGENTS.md) first.
