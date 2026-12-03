# BATODA Management and Financial System

A Windows desktop app for managing a tricycle operators and drivers association (BATODA). It handles members, tricycles, dues, finances, assistance requests, schedules and an inbox, all in one place.

Final project, BSIT 1.

## Features

- **Dashboard**: member totals, request counts, system activity log
- **Members**: registration, edit, membership renewal, transfer of membership
- **Tricycles**: vehicle records, body numbers, vehicle transfer history
- **Finance**: member payments, butaw (dues), tax balances, BATODA funds
- **Assistance requests**: financial assistance tickets, history and action log
- **Schedule**: calendar of events and attendance
- **Fare matrix**: fare table management
- **Inbox**: Gmail and Google Forms responses (via Google APIs)
- **Accounts and settings**: user accounts, login, backup

## Tech stack

| Part | Technology |
|------|------------|
| UI | Windows Forms (C#, .NET Framework 4.7.2) |
| Database | Microsoft SQL Server Express (`BatodaDb`) |
| Integrations | Google Gmail API, Google Sheets API (Forms responses) |
| Other packages | WebView2, Newtonsoft.Json |

## Requirements

- Windows 10 or 11
- Visual Studio 2019 or newer, with the **.NET desktop development** workload
- SQL Server Express (instance `localhost\SQLEXPRESS`)

## Setup

1. **Clone**
   ```bash
   git clone https://github.com/AroneHaha/batoda.git
   ```
2. **Open** `BATODA.sln` in Visual Studio. NuGet packages are in `packages/`; if any are missing, right-click the solution and choose **Restore NuGet Packages**.
3. **Create the database**
   - In Visual Studio: **View > Server Explorer > Connect to Database > Microsoft SQL Server**
   - Server name: `localhost\SQLEXPRESS`, check **Trust Server Certificate**
   - Create a database named `BatodaDb`
   - Right-click it, choose **New Query**, and run the table scripts in [`BATODA/Database Guide & Queries/`](BATODA/Database%20Guide%20%26%20Queries/) (start with `DbConnectionGuide.txt`) and [`BATODA/Queries/`](BATODA/Queries/)
4. **Google credentials (for the Inbox only)**. These files are not in the repo. Get them from the Google Cloud Console and place them at:
   - `BATODA/Modules/Inbox Module/GmailAuth/credentials.json`
   - `BATODA/Modules/Inbox Module/GformAuth/gforms-credentials.json`
5. **Run**: press **F5**.

The connection string used throughout the code is:

```
Data Source=localhost\SQLEXPRESS;Initial Catalog=BatodaDb;Integrated Security=True;TrustServerCertificate=True
```

If your SQL Server instance has a different name, update it in the classes under `BATODA/Helpers/Database/` and `BATODA/Modules/`.

## Project structure

```
BATODA/
├── BATODA.sln
├── packages/                     NuGet packages
└── BATODA/
    ├── Program.cs                entry point
    ├── LoginForm.cs              login screen
    ├── MainMenuForm.cs           main window and navigation
    ├── User Control Forms/       one UserControl per screen
    ├── Modules/                  logic per feature (Members, Finance, Inbox, ...)
    ├── Helpers/                  shared database and DataGrid helpers
    ├── Database Guide & Queries/ table scripts and DB setup guide
    ├── Queries/                  extra SQL scripts
    ├── Fonts/  Pictures/  Resources/  UI Displays/
    └── App.config
```

## Contributors

- Mhaku Jose Manalili, System Designer
- Rod Erick Dulalia, Visual Designer
- Mark Arone Dela Cruz, Backend Developer

## License

For academic purposes. All rights reserved by the authors.
