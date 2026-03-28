# Learning Logs — Week 5 JSP Security Workshop

## User Login with BCrypt Password Verification

> **Registration works — users are in the database with hashed passwords.** Now build the login page so they can authenticate.

---

## Why This Week Matters

In the **Tutorial**, you built user registration — a form that validates input, hashes the password with BCrypt, and stores the user in the database. But there's no way to **log in** yet. The login page was provided complete as a redirect target for registration.

Now you **strip it down and rebuild it**, then wire up the `LoginServlet` to actually authenticate users:

| Tutorial (What You Know) | Workshop (What's New) |
|--------------------------|----------------------|
| `register.jsp` — 4 input fields, EL error display | `login.jsp` — same layout, only 2 fields |
| `RegisterServlet` doPost — validate, hash, insert | `LoginServlet` doPost — find user, verify hash |
| `PasswordUtil.getHashPassword()` — create hash | `PasswordUtil.checkPassword()` — verify against hash |
| Forward on error, redirect to `/login` | Forward on error, redirect to `/topic` |
| Specific error messages per field | **One generic error** for security (no enumeration) |

```mermaid
graph TD
    A[Browser: GET /login] --> B[LoginServlet doGet]
    B --> C[Forward to login.jsp]
    C --> D[User fills form + submits]
    D --> E[LoginServlet doPost]
    E --> F{Find user by username}
    F -->|Not found| G[Set error: Invalid username or password.]
    G --> H[Forward back to login.jsp]
    H --> D
    F -->|Found| I{Verify password with BCrypt}
    I -->|Mismatch| G
    I -->|Match| J[Redirect to /topic]
```

---

## What's Already Done

**Everything** from the tutorial is provided complete — no changes needed:

| Category | Files | Status |
|----------|-------|--------|
| Entities | `Topic.java` (with userId), `Entry.java`, `User.java` | Provided |
| DAOs | `TopicDao`/`TopicDaoImpl`, `EntryDao`/`EntryDaoImpl`, `UserDao`/`UserDaoImpl` | Provided |
| Servlets | `TopicServlet`, `EntryServlet`, `RegisterServlet` | Provided |
| JSPs | `topic-list.jsp`, `topic-add-edit.jsp`, `entry-list.jsp`, `entry-add-edit.jsp`, `register.jsp` | Provided |
| Utils | `DatabaseConnection`, `ValidationUtil`, `PasswordUtil` | Provided |
| CSS | `main.css`, `topic-list.css`, `topic-add.css`, `entry-list.css`, `entry-add.css`, `auth.css` | Provided |
| SQL | `learninglog.sql` (with users table), `seed.sql` (with testuser) | Provided |

> **Note:** Topic CRUD works without logging in — you can visit `/topic` directly and manage topics. Notice there's no protection. Week 7 adds a session filter to enforce authentication, so users must log in before accessing topics.

---

## What You'll Build

7 TODOs across 2 files:

| # | File | What You'll Build |
|---|------|-------------------|
| 1-3 | `login.jsp` | Login page — directives, head with auth layout, form with error display |
| 4-7 | `LoginServlet.java` | Login servlet — UserDao field, find user, verify password, redirect |

Your **direct reference** is `register.jsp` from the tutorial — `login.jsp` follows the same auth layout pattern with fewer fields.

---

## Architecture

### Login Request Flow

```
Browser → GET /login → LoginServlet.doGet() → login.jsp (empty form)
Browser → POST /login → LoginServlet.doPost() → UserDao.findByUsername()
                                               → PasswordUtil.checkPassword()
                                               → Redirect to /topic (success)
                                               → Forward to login.jsp (error)
```

### login.jsp vs register.jsp

Both pages use the same `auth-page` layout (centered card with logo). The differences:

| | register.jsp | login.jsp |
|---|---|---|
| **Title** | `<h2>Register</h2>` | `<h2>Login</h2>` |
| **Input fields** | 4 (username, email, password, confirm) | 2 (username, password) |
| **Value retention** | Username + email: `${param.username}`, `${param.email}` | Username only: `${param.username}` |
| **Password fields** | No value retention (security) | No value retention (security) |
| **Link** | "Already have an account? Log in" → `/login` | "Don't have an account? Register" → `/register` |
| **Form action** | POST to `/register` | POST to `/login` |
| **Page title** | "Learning Log — Register" | "Learning Log — Login" |

---

## Project Structure

```
learning-logs-web-jsp-security-workshop/
├── pom.xml                                    WAR packaging + Jakarta EE + BCrypt deps
├── sql/
│   ├── learninglog.sql                        Database schema (users + topics + entries)
│   └── seed.sql                               Sample data (testuser with BCrypt hash)
├── references/                                6 guides covering security concepts
├── src/main/
│   ├── java/com/learninglogs/
│   │   ├── controller/
│   │   │   ├── TopicServlet.java              Provided
│   │   │   ├── EntryServlet.java              Provided
│   │   │   ├── RegisterServlet.java           Provided
│   │   │   └── LoginServlet.java              ★ TODOs 4-7
│   │   ├── entity/
│   │   │   ├── Topic.java                     Provided
│   │   │   ├── Entry.java                     Provided
│   │   │   └── User.java                      Provided
│   │   ├── dao/
│   │   │   ├── TopicDao.java                  Provided
│   │   │   ├── TopicDaoImpl.java              Provided
│   │   │   ├── EntryDao.java                  Provided
│   │   │   ├── EntryDaoImpl.java              Provided
│   │   │   ├── UserDao.java                   Provided
│   │   │   └── UserDaoImpl.java               Provided
│   │   └── utils/
│   │       ├── DatabaseConnection.java        Provided
│   │       ├── ValidationUtil.java            Provided
│   │       └── PasswordUtil.java              Provided
│   └── webapp/
│       ├── static/
│       │   ├── css/
│       │   │   ├── main.css                   Provided
│       │   │   ├── topic-list.css              Provided
│       │   │   ├── topic-add.css               Provided
│       │   │   ├── entry-list.css              Provided
│       │   │   ├── entry-add.css               Provided
│       │   │   └── auth.css                    Provided
│       │   ├── images/book.png                Provided
│       │   └── js/                            Empty (future use)
│       └── WEB-INF/
│           ├── views/
│           │   ├── topic-list.jsp              Provided
│           │   ├── topic-add-edit.jsp           Provided
│           │   ├── entry-list.jsp              Provided
│           │   ├── entry-add-edit.jsp           Provided
│           │   ├── register.jsp                Provided (your reference!)
│           │   └── login.jsp                   ★ TODOs 1-3
│           └── web.xml                        Provided
```

---

## TODO List

### JSP — Login Page (`WEB-INF/views/login.jsp`)

| # | Title | What You Build |
|---|-------|---------------|
| 1 | JSP Directives | `<%@ page %>` + `<%@ taglib %>` |
| 2 | Head + Auth Header | `<head>` with main.css + auth.css, centered logo header |
| 3 | Login Form | POST form with 2 inputs, `<c:if>` error display, `${param.username}` retention, register link |

### Java — Login Servlet (`controller/LoginServlet.java`)

| # | Title | What You Build |
|---|-------|---------------|
| 4 | Servlet Setup + doPost Start | Add `UserDao` field, override doPost, extract username + password |
| 5 | Find User | `userDao.findByUsername(username)`, forward with error if null |
| 6 | Verify Password | `PasswordUtil.checkPassword(password, user.getPassword())`, forward with error if false |
| 7 | Success Redirect | `response.sendRedirect(request.getContextPath() + "/topic")` |

---

## Key Concepts

### Authentication vs Authorization (Recap)

| | Authentication | Authorization |
|---|---------------|---------------|
| **Question** | **Who are you?** | **What can you do?** |
| **Action** | Verify identity (login/register) | Check permissions (access control) |
| **Week 5** | Register (tutorial) + Login (workshop) | Not yet |
| **Week 7** | Session tracks who's logged in | Filter controls page access |

### How `BCrypt.checkpw()` Works

During registration, BCrypt created a hash with an embedded salt:

```
$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
^^^^  ^^  ^^^^^^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
algo  cost  salt (22 chars)         hash (31 chars)
```

During login, `PasswordUtil.checkPassword()` calls `BCrypt.checkpw()` which:
1. **Extracts** the salt and cost from the stored hash string
2. **Re-hashes** the typed password using that same salt and cost
3. **Compares** the result to the stored hash
4. Returns `true` if they match, `false` otherwise

You never "decrypt" the password — BCrypt is **one-way**. You hash the input the same way and compare.

### Same Error Message — Security Practice

Both user-not-found and wrong-password show: **"Invalid username or password."**

```java
// User not found
if (user == null) {
    request.setAttribute("error", "Invalid username or password.");
    // ...
}

// Wrong password — SAME message
if (!PasswordUtil.checkPassword(password, user.getPassword())) {
    request.setAttribute("error", "Invalid username or password.");
    // ...
}
```

If the messages were different ("Username not found" vs "Wrong password"), an attacker could:
1. Try usernames until they get "Wrong password" — confirming the username exists
2. Focus brute-force attacks on that confirmed username

This is called **username enumeration**. A generic error message prevents it.

### Forward on Error, Redirect on Success

Same pattern as `RegisterServlet`:

| Outcome | Technique | Why |
|---------|-----------|-----|
| **Error** | `request.getRequestDispatcher(...).forward(...)` | Preserves request data — `${param.username}` shows typed value, `${error}` shows message |
| **Success** | `response.sendRedirect(...)` | Post/Redirect/Get — prevents form resubmission on browser refresh |

### No Session Yet — Login Doesn't Persist (and No Logout)

After a successful login, the user is redirected to `/topic`. But the app **doesn't remember** who logged in. If you navigate away and come back, there's no way to know the user's identity.

This also means there's **no logout** — because there's nothing to log out of. Logout means destroying a session, and sessions don't exist yet.

This is because **session management** isn't implemented yet. That's Week 7:

```java
// Week 7 adds this after successful login:
HttpSession session = request.getSession();
session.setAttribute("userId", user.getId());
session.setAttribute("username", user.getUsername());

// Week 7 adds this for logout:
request.getSession().invalidate();
response.sendRedirect(request.getContextPath() + "/login");
```

What Week 7 completes:

| Feature | Week 5 (Now) | Week 7 (Sessions) |
|---------|-------------|-------------------|
| Login | Validates credentials | Validates + creates session |
| Logout | Not possible | Destroys session, redirects to login |
| Identity | Unknown after redirect | `session.getAttribute("userId")` on every request |
| Topic ownership | Hardcoded `userId = 1` | Uses logged-in user's ID |
| Page protection | Anyone can visit `/topic` | Session filter redirects to `/login` |

For now, login validates credentials correctly but doesn't persist the login state.

---

## Database Setup

> **Note:** If you already have the `learning_logs` database from the tutorial, no changes needed — the schema is the same.

1. Start **MySQL** in XAMPP
2. Open **phpMyAdmin** (`http://localhost/phpmyadmin`)
3. Click the `learning_logs` database (or create it if it doesn't exist)
4. **Import** tab → Choose `sql/learninglog.sql` → Import
5. **Import** tab → Choose `sql/seed.sql` → Import

The seed data includes a test user you can use to verify login:
- **Username:** `testuser`
- **Password:** `Test@123`

---

## Getting Started

### Prerequisites

- **XAMPP** running (MySQL only — for the database)
- **IntelliJ IDEA Ultimate**
- **Java 25** installed

### Step 1: Setup Database

Follow the [Database Setup](#database-setup) instructions above.

### Step 2: Study the Provided Files

Before writing code, study these files — they're your reference:

- **`register.jsp`** — Your direct reference for building `login.jsp`. Same auth layout, same patterns
- **`RegisterServlet.java`** — Complete registration servlet. Your `LoginServlet` follows a similar doPost pattern
- **`PasswordUtil.java`** — You used `getHashPassword()` in the tutorial. Now you'll call `checkPassword()`
- **`UserDaoImpl.java`** — `findByUsername()` is already implemented. Your servlet calls it

### Step 3: Complete the TODOs

Work through the TODOs in order — JSP first, then Servlet:

1. **TODOs 1-3** — `login.jsp`: Build the login page (use `register.jsp` as reference)
2. **TODOs 4-7** — `LoginServlet.java`: Wire up doPost (find user, verify password, redirect)

### Step 4: Build and Run

Compile first to check for errors:
```
mvn clean compile
```

Then build and run:
```
mvn clean package cargo:run
```

- First run downloads Tomcat automatically (~30 seconds)
- Wait for: `Tomcat 10.x Embedded is started`
- Visit `http://localhost:9090/learning-logs/login`
- Press `Ctrl+C` to stop the server

> **Port note:** The default port is **9090** (not 8080) to avoid conflicts with other apps. If 9090 is also in use, override it:
> ```
> mvn clean package cargo:run -Dcargo.servlet.port=9191
> ```

> **Note:** Every time you change Java code, stop the server (`Ctrl+C`) and run `mvn clean package cargo:run` again.

---

## Test Cases

| # | Test | Expected Result |
|---|------|----------------|
| 1 | Visit `/login` | Login form with username + password fields |
| 2 | Login with valid credentials (`testuser` / `Test@123`) | Redirect to `/topic` (topic list page) |
| 3 | Login with wrong password | "Invalid username or password." error displayed |
| 4 | Login with non-existent username | Same error message (no username enumeration) |
| 5 | Check username field after error | Retains the typed value (`${param.username}` works) |
| 6 | Check password field after error | Cleared (security practice — passwords never echoed back) |
| 7 | Click "Register" link → register → login with new credentials | Full registration-to-login flow works |
| 8 | After successful login, navigate away and back | Login doesn't "stick" — no session management yet |
| 9 | Visit `/topic` directly (without logging in) | Topic list displays — no access control yet (Week 7) |
| 10 | Topic/entry CRUD operations | All still work as before — unaffected by login changes |

---

## Progress Tracker

### JSP
- [ ] **TODO 1** — login.jsp: Page directive + JSTL taglib directive
- [ ] **TODO 2** — login.jsp: Head with main.css + auth.css, auth header with logo
- [ ] **TODO 3** — login.jsp: Login form with `<c:if>` error display + `${param.username}` retention + register link

### Servlet
- [ ] **TODO 4** — LoginServlet: Add UserDao field, override doPost, extract username + password
- [ ] **TODO 5** — LoginServlet: Find user with `userDao.findByUsername()`, forward with error if null
- [ ] **TODO 6** — LoginServlet: Verify password with `PasswordUtil.checkPassword()`, forward with error if false
- [ ] **TODO 7** — LoginServlet: Redirect to `/topic` on successful login

### Final Checks
- [ ] `mvn clean compile` builds without errors
- [ ] `mvn clean package cargo:run` starts Tomcat successfully
- [ ] Login form displays at `/learning-logs/login`
- [ ] Valid credentials redirect to topic list
- [ ] Wrong password shows "Invalid username or password."
- [ ] Non-existent username shows the same error message
- [ ] Username retains value after failed login attempt
- [ ] Password field is cleared after failed login attempt
- [ ] Register link navigates to `/learning-logs/register`
- [ ] Full flow: register new user → login with new credentials → see topic list
- [ ] Login doesn't persist — no session yet (navigating away loses login state)
- [ ] Topic and entry CRUD still work normally

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| 404 Not Found | WAR not deployed or wrong URL | Run `mvn clean package cargo:run`, visit `/learning-logs/login` |
| 500 Internal Server Error | Java exception in servlet | Check terminal for stack trace |
| 405 Method Not Allowed | doPost not implemented | Complete TODO 4 — override doPost in LoginServlet |
| NullPointerException in doPost | UserDao field missing | Complete TODO 4 — add `private final UserDao userDao = new UserDaoImpl()` |
| Login always fails | Wrong `checkPassword` argument order | First arg = typed password, second arg = stored hash |
| Error message not showing | Missing `<c:if>` in login.jsp | Complete TODO 3 — add `<c:if test="${not empty error}">` |
| Username not retained after error | Missing `value` attribute | Add `value="${param.username}"` to username input |
| CSS not loading | Wrong contextPath | Check `${pageContext.request.contextPath}` in CSS links |
| "user or password mismatch!" | Using lecturer's error message | Use "Invalid username or password." (our standard) |

---

*Informatics College Pokhara — Java Programming By Sandesh Hamal*
