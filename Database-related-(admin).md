# Database Design

## Entities

The system consists of the following entities:

1. Users
2. Messages
3. Departments
4. Message Status

---

## Tables

### Users

Stores information about users submitting the form.

Fields:

* id
* first_name
* last_name
* email
* phone

---

### Messages

Stores contact form submissions.

Fields:

* id
* user_id
* department_id
* status_id
* subject
* message
* created_at

---

### Departments

Defines categories for messages.

Examples:

* Sales
* Support
* Technical
* General

---

### Message Status

Tracks the state of each message.

Examples:

* new
* in_progress
* resolved

---
## Data Type Optimization

Different data types are used based on expected data size:

* TINYINT → used for small tables like departments and status
* INT → used for users
* BIGINT → used for messages (to support large datasets)
* TEXT → used for message content

This improves memory efficiency and scalability.
---

## Relationships

* One user can have multiple messages
* One department can have multiple messages
* One status can apply to multiple messages

This is a one-to-many relationship structure.

---



---

## Indexing

Indexes are used to improve query performance.

Indexes are added on:

* email
* user_id
* department_id
* status_id
* created_at

These help in faster searching and filtering.

---

## Example Query

SELECT u.first_name, u.email, d.name, m.subject, s.status_name
FROM messages m
JOIN users u ON m.user_id = u.id
JOIN departments d ON m.department_id = d.id
JOIN message_status s ON m.status_id = s.id;

---
