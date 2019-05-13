### Various Database model designs 

http://databaseanswers.org/data_models/index.htm  <br>

### To install scott and sample databases <br>
alter session set "_ORACLE_SCRIPT"=true;

commit;
@?/C:/<oracle_home>/virtual/product/12.2.0/dbhome_1/rdbms/admin/utlsampl.sql;

@C:\<oracle_home>\app\oracle\product\10.2.0\server\RDBMS\ADMIN\utlsampl.sql;

### Explain plan for query

EXPLAIN PLAN FOR select * from dept where deptno = 40;<br>
Explained.<br>
SQL> set linesize 132<br>
SQL> SELECT * FROM TABLE(dbms_xplan.display)<br>


### Pivot rows to columns

select * from ( <br>
select PAA_CATEGORY ,IS_DEFAULT, CB_2008_PL from RCAST_CST_OUTBOUND_FEED_FREVAL where <br>
Forecast_Period = '25-JAN-2018'  AND JOB_ID = 3680  <br>
AND (PAA_CATEGORY LIKE 'Other Credit%') <br>
) <br>
**pivot ( sum(CB_2008_PL) for IS_DEFAULT in ( 'Y' Is_Default_Y, 'N' Is_Default_N, 'I' Is_Default_I ))**
order  by 4 desc, 2 desc, 3 desc ;