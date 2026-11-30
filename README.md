# Online Voting System (Java)

A Java application that lets registered voters cast their vote online and lets an administrator manage candidates and view results. It replaces paper ballots with a simple, secure and transparent digital process.

## About the project
Traditional voting needs long queues, manual counting and a lot of paperwork, which can cause delays and counting errors. This system lets eligible voters log in, choose a candidate and submit one vote. Votes are stored in a database and counted automatically, so results are fast and accurate.

## Features

**Voter**
- Register and log in with a unique ID and password
- View the list of candidates
- Cast one vote only, and see a confirmation message
- Cannot vote again once the vote is recorded

**Admin**
- Secure admin login
- Add, edit and remove candidates
- Start and close the election
- View results and the total vote count for each candidate
- Manage registered voters

**System**
- Duplicate-vote prevention
- Input validation and clear error messages
- Passwords stored as hashes, not plain text

## Tech stack
- **Language:** Java
- **Interface:** [Swing / JavaFX / JSP and Servlets: choose yours]
- **Database:** [MySQL / SQLite] with JDBC
- **IDE:** [IntelliJ IDEA / Eclipse / NetBeans]

## Project structure
```
online-voting-system-java/
├── src/
│   ├── model/        # Voter, Candidate, Vote classes
│   ├── dao/          # Database access code
│   ├── service/      # Voting and result logic
│   └── ui/           # Screens or servlets
├── database/         # SQL scripts to create tables
├── screenshots/
└── README.md
```

## How to run
1. Install **JDK 17 or later** and [MySQL, if used].
2. Clone the repository:
   ```
   git clone https://github.com/<your-username>/online-voting-system-java.git
   ```
3. Run the SQL script in `database/` to create the tables.
4. Set your database URL, username and password in the configuration file.
5. Open the project in your IDE and run the `Main` class.

## Default admin login
Username: `admin`  Password: `[set your own]`
Change this before using the system in any real setting.

## Screenshots
Add images of the login, voting and results screens in the `screenshots` folder.

## Future scope
- OTP or email verification for voters
- Face or fingerprint authentication
- Encrypted vote storage
- Web and mobile versions
- Multiple elections and positions
- Result charts and downloadable reports

## Team
- [Name] ([Register number])

## License
For educational use. Add a license such as MIT if you want others to reuse it.
