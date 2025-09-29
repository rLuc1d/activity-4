# activity-4
# SQL JOINs Explained & API Reports Endpoints

## SQL JOIN Types Explained

### INNER JOIN
Returns only matching records from both tables. Like finding common friends between two people.

### LEFT JOIN  
Returns all records from the left table with matching records from the right table. Shows everything from the left, plus matches from the right.

### RIGHT JOIN
Returns all records from the right table with matching records from the left table. Shows everything from the right, plus matches from the left.

### FULL OUTER JOIN
Returns all records when there's a match in either table. Combines LEFT and RIGHT JOIN results.

### CROSS JOIN
Returns every possible combination of records from both tables. Creates a Cartesian product.

### SELF JOIN
Joins a table to itself to find relationships within the same data. Useful for hierarchical data.

## API Reports Endpoints

All endpoints require Bearer Token authentication.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/reports/users-with-roles` | GET | Users with their assigned roles (INNER JOIN) |
| `/api/reports/users-with-profiles` | GET | All users with profile info if available (LEFT JOIN) |
| `/api/reports/roles-right-join` | GET | All roles including unassigned ones (RIGHT JOIN) |
| `/api/reports/profiles-full-outer` | GET | Complete users and profiles union (FULL OUTER JOIN) |
| `/api/reports/user-role-combos` | GET | Every user × role combination (CROSS JOIN) |
| `/api/reports/referrals` | GET | Referral relationships between users (SELF JOIN) |
| `/api/reports/latest-login` | GET | Most recent login per user (SUBQUERY JOIN) |
