Welcome to the Krishna_informatica wiki!
LAG() & LEAD:-
==============

* Used To Compare Value Of Cuurent Row With Previous OR Following Rows.

   LAG():- Used To Access Previuos Row Data Along With The Current Row Data.
  LEAD():- Used To Access Next row Data Along With The Current Row Data.

LAG() SYNTAX:- LAG(columnname,offset,default_value)over(partition by columname order by column name [ASC/DESC].
     Here  offset(take 1 default),default_value(take null default)--Optinol.
           Over is Clause.
           partition by--optinol
           order by --Mandatory.

LEAD() SYNTAX:- LAG/LEAD(columnname,offset,default_value)over(partition by columname order by column name [ASC/DESC].

EXAMPLES OF LAG():
-------------------
 SELECT * FROM EMP;
 SELECT ENAME,SAL,LAG(SAL)OVER(ORDER BY SAL DESC) AS PREV_ROW FROM EMP;
 SELECT ENAME,SAL,LAG(SAL,1,0)OVER(ORDER BY SAL DESC) AS PREV_ROW FROM EMP; ---(We get same output)(replace null into 0 and 1 row is previous row) SELECT ENAME,SAL,LAG(SAL,2,0)OVER(ORDER BY SAL DESC) AS PREV_ROW FROM EMP;----(We get 2 previous row)
 SELECT ENAME,SAL,LAG(SAL,3,0)OVER(ORDER BY SAL DESC) AS PREV_ROW FROM EMP;----(We get 3 previous row)

EACH DEPT WISE USE PARTITION BY:

SELECT ENAME,SAL,DEPTNO,LAG(SAL,1,0)OVER(PARTITION BY DEPTNO ORDER BY SAL DESC) AS PREV_ROW FROM EMP;

EXAMPLES OF LEAD(): 
------------------
           SELECT * FROM EMP;
           SELECT ENAME,SAL,LEAD(SAL)OVER(ORDER BY SAL DESC) AS NEXT_ROW FROM EMP;
           SELECT ENAME,SAL,LEAD(SAL,1,0)OVER(ORDER BY SAL DESC) AS NEXT_ROW FROM EMP;
           SELECT ENAME,SAL,LEAD(SAL,2,0)OVER(ORDER BY SAL DESC) AS NEXT_ROW FROM EMP;

EACH DEPT WISE USE PARTITION BY:

SELECT ENAME,SAL,DEPTNO,LEAD(SAL,1,0)OVER(PARTITION BY DEPTNO ORDER BY SAL DESC) AS NEXT_ROW FROM EMP;

=========================END==========================================================    
