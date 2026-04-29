# School Election System

A complete, secure, real-time school election system built with PHP + MySQL + JavaScript.

## Requirements
- PHP 8.0+
- MySQL 5.7+ / MariaDB 10.4+
- XAMPP (or any Apache/PHP/MySQL stack)

## Setup

### 1. Database
```sql
-- In phpMyAdmin or MySQL CLI:
source C:/xampp/htdocs/election_system/database/schema.sql
```

### 2. Configuration
Edit `config/db.php` if your MySQL credentials differ from defaults:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');  // change if needed
define('DB_NAME', 'election_system');
```

### 3. Access
- **URL:** `http://localhost/election_system/`
- **Admin:** Student ID `ADMIN001` / Password `password` *(change immediately!)*
- **Officer:** Student ID `OFF001` / Password `password`
- **Voter:** Student ID `2026-0001` / Password `password`

> ⚠️ The seed data uses `password` as the hash for demo. In production, use strong passwords.

## File Structure
```
election_system/
├── index.php               # Root redirect
├── login.php               # Login page
├── logout.php              # Logout
├── vote.php                # Voting page (voters)
├── receipt.php             # Vote receipt
├── results.php             # Live results (voters)
├── config/
│   ├── db.php              # PDO connection
│   ├── auth.php            # Login/session/roles
│   └── functions.php       # Helpers
├── includes/
│   └── layout.php          # Shared navbar/sidebar/head
├── admin/
│   ├── dashboard.php       # Live dashboard + charts
│   ├── candidates.php      # Manage candidates
│   ├── voters.php          # Manage voters (+ CSV import)
│   ├── positions.php       # Manage positions
│   ├── partylists.php      # Manage partylists
│   ├── results.php         # Full results view
│   ├── export.php          # CSV/PDF export
│   ├── audit.php           # Audit logs
│   ├── settings.php        # Election settings + timer
│   └── reset.php           # Reset votes (danger)
├── api/
│   ├── vote.php            # POST: submit vote
│   ├── results.php         # GET: live results JSON
│   ├── audit.php           # GET: audit logs JSON
│   ├── settings.php        # GET: election settings JSON
│   └── autolock.php        # Cron: auto start/stop election
├── assets/
│   └── css/style.css       # Dark theme (gold + dark)
├── uploads/                # Candidate/user photos
└── database/
    └── schema.sql          # Full DB schema + seed data
```

## Features
- 🔐 Secure login (bcrypt passwords, session management)
- 🗳️ One vote per position, duplicate prevention (DB unique constraint)
- ⏱️ Election timer with auto-lock (via `api/autolock.php` cron)
- 📊 Live dashboard with Chart.js (doughnut + line charts)
- 👥 Role-based access: Admin / Officer / Voter
- 📋 Candidate management with photo upload
- 🏛️ Partylist system with custom colors
- 📥 CSV bulk import for voters
- 📄 Export results as CSV (Excel) or PDF (print)
- 🧾 Vote receipt for voters
- 📝 Full audit log of all actions
- 🌙 Dark mode UI (gold #FFB400 + dark #1F1F1F)

## Auto-Lock Setup (Windows Task Scheduler)
To auto-start/stop the election based on the configured times:
1. Open Task Scheduler
2. Create a Basic Task → Trigger: Daily, repeat every 1 minute
3. Action: `C:\xampp\php\php.exe C:\xampp\htdocs\election_system\api\autolock.php`

## Security Notes
- All DB queries use PDO prepared statements (SQL injection safe)
- Passwords hashed with bcrypt (cost 12)
- Session regenerated on login (session fixation prevention)
- CSRF: forms are server-side POST only with session checks
- Double-vote prevented by DB UNIQUE constraint on `(voter_id, position_id)`
- Input sanitized with `htmlspecialchars` on all output
