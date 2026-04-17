The relational design allows powerful queries like:

### Example Query:
sql


SELECT 
    u.first_name,
    u.email,
    d.name AS department,
    m.subject,
    s.status_name
FROM messages m
JOIN users u ON m.user_id = u.id
JOIN departments d ON m.department_id = d.id
JOIN message_status s ON m.status_id = s.id;