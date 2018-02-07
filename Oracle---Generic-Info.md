### Various Database model designs 

http://databaseanswers.org/data_models/index.htm  <br>

### Explain plan for query

EXPLAIN PLAN FOR select * from dept where deptno = 40;<br>
Explained.<br>
SQL> set linesize 132<br>
SQL> SELECT * FROM TABLE(dbms_xplan.display)<br>