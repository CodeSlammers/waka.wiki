## "Can't connect to MySQL server on 'localhost' :


 ```File "C:\Users\amaty\AppData\Local\Programs\Python\Python36-32\lib\site-packages\MySQLdb\connections.py", line 204, in __init__
    super(Connection, self).__init__(*args, **kwargs2)
sqlalchemy.exc.OperationalError: (_mysql_exceptions.OperationalError) (2003, "Can't connect to MySQL server on 'localhost' (10061)") (Background on this error at: http://sqlalche.me/e/e3q8)
```


*if this error occurs, this error message suggests that your MySQL server is not on. Therefore, to avoid this error you should activate your My SQL and Apache server in XAMP.