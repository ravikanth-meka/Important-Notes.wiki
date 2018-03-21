### To find Table/DB Size

select * from all_tables;

select  owner, table_name, num_rows, round((num_rows * avg_row_len)/(1024 * 1024)) MB 
from **all_tables** <br>
where owner not like 'SYS%'  -- Exclude system tables.<br>
and num_rows > 0  -- Ignore empty Tables.<br>
--and tablespace_name='RCAST_GSST_P'  -- Use if table space is known<br>
order by MB desc -- Biggest first.<br>
;


select a.tablespace_name,
(select sum(b.bytes)/1024/1024/1024 from dba_data_files b where a.tablespace_name=b.tablespace_name) as **GB_TOT,** <br>
(select sum(c.bytes)/1024/1024/1024 from dba_free_space c where a.tablespace_name=c.tablespace_name) as **GB_AVAIL**, <br>
100*(select sum(c.bytes) from dba_free_space c where a.tablespace_name=c.tablespace_name)/(select sum(b.bytes) from **dba_data_files** b <br>
 where a.tablespace_name=b.tablespace_name) as PERC_FREE
from **dba_tablespaces** a where tablespace_name='RCAST_GSST_P';

### To Find roles assigned to the user
select * from SYS.user_role_privs;

### To Find previleges assigned to the role
select * from SYS.DBA_SYS_PRIVS where grantee like 'CITI_RLM_ROLE%';

select * from all_tables ; <br>
select * from role_tab_privs; <br>