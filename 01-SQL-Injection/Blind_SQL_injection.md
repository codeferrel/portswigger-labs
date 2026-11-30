Lab: Blind SQL injection with conditional responses

This lab contains a blind SQL injection vulnerability. The application uses a tracking cookie for analytics, and performs a SQL query containing the value of the submitted cookie.
The results of the SQL query are not returned, and no error messages are displayed. But the application includes a Welcome back message in the page if the query returns any rows.
The database contains a different table called users, with columns called username and password. You need to exploit the blind SQL injection vulnerability to find out the password of the administrator user.

To solve the lab, log in as the administrator user. 
![before solve](image/sql11b.png)
1.To solve this lab we should identify the tracking id  , use simle payload like, tracking 'and 1=1-- to identify id is exist because 1=1-- always true and if we change 1=0-- is false because id is not exist.

![proses](image/sql11p1.png)
2.confirm that we have a users table
'and (select 'x' from users LIMIT 1)='x' -- ,x is represent any value.
![proses](image/sql11p2.png)