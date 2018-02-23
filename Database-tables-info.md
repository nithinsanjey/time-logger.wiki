This table is not used in the current master branch - it was dropped when the project evolved. However, this was its structure when used.
1. `mysql> describe user_tbl;`
1. `+-------+--------------+------+-----+---------+----------------+`
1. `| Field | Type         | Null | Key | Default | Extra          |`
1. `+-------+--------------+------+-----+---------+----------------+`
1. `| id    | int(11)      | NO   | PRI | NULL    | auto_increment |`
1. `| name  | varchar(100) | NO   |     | NULL    |                |`
1. `+-------+--------------+------+-----+---------+----------------+`
1. `2 rows in set (0.03 sec)`

The following tables are used in the current master branch
1. `mysql> describe user_login;`
1. `+----------+-------------+------+-----+---------+-------+`
1. `| Field    | Type        | Null | Key | Default | Extra |`
1. `+----------+-------------+------+-----+---------+-------+`
1. `| USERNAME | varchar(30) | NO   | PRI | NULL    |       |`
1. `| PASSWORD | varchar(30) | NO   |     | NULL    |       |`
1. `+----------+-------------+------+-----+---------+-------+`
1. `2 rows in set (0.00 sec)`

1. `mysql> describe user_notes;`
1. `+----------+--------------+------+-----+---------+-------+`
1. `| Field    | Type         | Null | Key | Default | Extra |`
1. `+----------+--------------+------+-----+---------+-------+`
1. `| username | varchar(30)  | NO   | MUL | NULL    |       |`
1. `| notes    | varchar(100) | NO   |     | NULL    |       |`
1. `| date     | date         | YES  |     | NULL    |       |`
1. `| time     | time         | YES  |     | NULL    |       |`
1. `+----------+--------------+------+-----+---------+-------+`
1. `4 rows in set (0.00 sec)`
