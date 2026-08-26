# User Stories

## Admin User Stories

### 1.Admin Login
As an Admin, I want to log in with a username and password, so that I can securely access the admin dashboard.

Acceptance Criteria:

1. Valid credentials grant access to the admin dashboard.
2. Invalid credentials return an error without revealing which field was wrong.
3. Sessions expire after a period of inactivity.

Priority: High

Story Points: 3 

Notes:

- Passwords must be stored using BCrypt, never in plain text.
- Failed login attempts should be logged for security auditing.

### 2.Manage Doctor Accounts
As an Admin, I want to add, edit, and deactivate doctor accounts, so that the doctor directory stays accurate and only active doctors can log in.

Acceptance Criteria:

1. A new doctor can be added with name, specialty, email, and available hours.
2. An existing doctor's details can be updated.
3. A deactivated doctor can no longer log in but their historical records remain intact.

Priority: High 

Story Points: 5 

Notes:
-Deactivation should be a soft delete (status flag), not a hard delete, to preserve appointment history.







