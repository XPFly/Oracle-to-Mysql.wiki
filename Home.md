
| oracle | mysql | 描述 |
| ------ | ------ | ------ |
| NVL() | IFNULL(expression_1,expression_2) |
| to_char() | date_format()/time_format() | 例:DATE_FORMAT(now(),'%Y-%m-%d %H:%i:%s') |
| sysdate | now()/sysdate() | <a href="#1">now()与sysdate()区别</a> |
| rownum = 1 | limit 1 |
| COUNT (1) | COUNT(1) | `COUNT`与`(1)`之间:mysql不能有空格，oracle无所谓 |
| sysdate-numtodsinterval(20,'minute') | date_sub(sysdate(),interval 20 minute) | 日期相减(date_sub)，日期相加(date_add) <a href="#dateadd">注意</a> |
| merge into | insert into ON DUPLICATE KEY UPDATE |
| START WITH 条件1 CONNECT BY PRIOR 条件2 | 自定义函数 | [参考《Mysql中的递归层次查询》](https://blog.csdn.net/zhangpengself520/article/details/77451805) |
| listagg(b.dept_code, ',') within group(order by b.dept_code) as deptCode | group_concat(b.dept_code order by b.dept_code asc separator ',') as deptCode | 行转列 |

				
#### <a name="1">now()与sysdate()区别</a>
```sql
mysql> select now() as '睡眠前', sleep(3), now() as '睡眠后';
+---------------------+----------+---------------------+
| 睡眠前               | sleep(3) | 睡眠后               |
+---------------------+----------+---------------------+
| 2018-11-30 16:45:04 |        0 | 2018-11-30 16:45:04 |
+---------------------+----------+---------------------+
1 row in set (3.02 sec)

mysql> select sysdate() as '睡眠前', sleep(3), sysdate() as '睡眠后';
+---------------------+----------+---------------------+
| 睡眠前               | sleep(3) | 睡眠后               |
+---------------------+----------+---------------------+
| 2018-11-30 16:45:23 |        0 | 2018-11-30 16:45:26 |
+---------------------+----------+---------------------+
1 row in set (3.01 sec)
```
      
#### <a name="dateadd">注意mapper.xml中查询条件里的时间加减</a>
```sql
oracle：
<if test="@Ognl@isNotEmpty(cteDtEnd)">and ord.cte_dt-1 &lt; #{cteDtEnd,jdbcType=TIMESTAMP}</if>
mysql：
<if test="@Ognl@isNotEmpty(cteDtEnd)">and date_sub(ord.cte_dt, interval 1 day) &lt; #{cteDtEnd,jdbcType=TIMESTAMP}</if>
```

								  				
									

								

																	

			

					