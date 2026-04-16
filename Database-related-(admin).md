<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗄️ Database Design</h1><h2>📌 Entities</h2><ol><li><p>Users</p></li><li><p>Messages</p></li><li><p>Departments</p></li><li><p>Message Status</p></li></ol><hr><h2>🧩 Tables</h2><h3>Users</h3><ul><li><p>Stores user details</p></li><li><p>One user can have multiple messages</p></li></ul><h3>Messages</h3><ul><li><p>Stores contact form submissions</p></li><li><p>Linked to users, departments, and status</p></li></ul><h3>Departments</h3><ul><li><p>Categorizes messages (Sales, Support, etc.)</p></li></ul><h3>Message Status</h3><ul><li><p>Tracks progress (new, in_progress, resolved)</p></li></ul><hr><h2>🔗 Relationships</h2><ul><li><p>One user → many messages</p></li><li><p>One department → many messages</p></li><li><p>One status → many messages</p></li></ul><hr><h2>⚙️ Data Type Optimization</h2>
Field | Type | Reason
-- | -- | --
message.id | BIGINT | large scale
user.id | INT | moderate scale
department.id | TINYINT | few values
status.id | TINYINT | limited states

<hr><h2>⚡ Indexing</h2><p>Indexes are used to improve query performance.</p><p>Example:</p><ul><li><p>email → fast lookup</p></li><li><p>user_id → fast joins</p></li><li><p>created_at → sorting</p></li></ul><hr><h2>🧪 Example Query</h2><pre><code class="language-sql">SELECT u.first_name, d.name, m.subject
FROM messages m
JOIN users u ON m.user_id = u.id
JOIN departments d ON m.department_id = d.id;
</code></pre><hr></body></html><!--EndFragment-->
</body>
</html>