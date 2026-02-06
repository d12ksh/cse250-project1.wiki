Hey everyone,

I’ve set up the project **from scratch** so we can all be on the same page. Please read this slowly — it’s written assuming **zero prior knowledge**.
I’m not rushing into coding yet. The goal is that everyone understands **what we’re building, how it works, and how we’ll work together**.

---

### 1) What this project is (simple English)

We are building a **Contact Us web system**.

From a user’s point of view:

* A user opens a website
* They see a Contact Us form
* They enter their name, email, and a message
* They click submit
* They see a confirmation message
* The website owner receives the message
* The user also gets a confirmation email

That’s it. This is what many real websites do.

---

### 2) How the system works (big picture)

There are **four parts**:

1. **Frontend (HTML + CSS + JavaScript)**

   * This is the website page
   * It shows the form
   * It sends the form data

2. **Backend (Node.js + Express)**

   * This is the server
   * It receives the form data
   * It decides what to do with it

3. **Database (MariaDB)**

   * This stores all messages permanently
   * Even if email fails, data is still saved

4. **Email**

   * Sends notification to the website owner
   * Sends confirmation to the user

Flow:
User → Website → Server → Database → Emails

---

### 3) How the project is planned (PHASES)

I split the project into **clear phases** so it’s easy to follow.

* **Phase 1 – Backend**

  * Create server
  * Receive contact form data

* **Phase 2 – Database**

  * Create database
  * Store messages

* **Phase 3 – Frontend**

  * Create Contact Us page
  * Send data to backend

* **Phase 4 – Email**

  * Email to admin
  * Confirmation email to user

We will do **one phase at a time**, not everything together.

---

### 4) GitHub setup (already done)

I have already:

* Created clean project folders (frontend / backend / database)
* Written a proper README (project explanation)
* Added a Wiki with:

  * User perspective overview
  * System flow + development plan
* Created GitHub Issues for each phase
* Added labels to issues (Phase 1, Phase 2, etc.)
* Set up `.gitignore` properly
* Installed required tools in WSL (Node.js, MariaDB)

You do NOT need to redo this.

---

### 5) What GitHub Issues mean (very important)

Issues are **NOT code**.

Think of them as a **to-do list**.

Example:

* Issue: “Backend setup and API creation”

  * This means: “Now we are working on backend”

We:

* Write code normally
* Commit and push code normally
* When that task is finished → we **close the issue**

There is no “start button”.
We just decide which issue we are working on.

---

