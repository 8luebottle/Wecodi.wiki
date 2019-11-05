**WIP**

**users**
```
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| email       | varchar(50)  | NO   |     | NULL    |                |
| first_name  | varchar(20)  | NO   |     | NULL    |                |
| last_name   | varchar(20)  | NO   |     | NULL    |                |
| social_id   | varchar(100) | YES  |     | NULL    |                |
| is_admin    | tinyint(1)   | NO   |     | NULL    |                |
| is_blocked  | tinyint(1)   | NO   |     | NULL    |                |
| deleted     | tinyint(1)   | NO   |     | NULL    |                |
| visit_count | int(11)      | NO   |     | NULL    |                |
| last_login  | datetime(6)  | YES  |     | NULL    |                |
| created_at  | datetime(6)  | NO   |     | NULL    |                |
| updated_at  | datetime(6)  | NO   |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
```

**profiles**
```
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| nickname    | varchar(50)  | NO   |     | NULL    |                |
| bio         | varchar(254) | NO   |     | NULL    |                |
| profile_img | varchar(500) | YES  |     | NULL    |                |
| created_at  | datetime(6)  | NO   |     | NULL    |                |
| updated_at  | datetime(6)  | NO   |     | NULL    |                |
| user_id     | int(11)      | NO   | MUL | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
```