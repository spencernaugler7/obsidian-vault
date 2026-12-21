---
tags:
  - sql
---
## Finding Stuff

### Find tables with column name

```sql
select t.name as TableName, c.name as ColumnName
from sys.columns c
inner join sys.tables t on t.object_id = c.object_id
where c.name like '<table_name>'
```

### Search through stored procedures body text.
```sql
select object_name(p.object_id) "SP Name", 
	object_definition(p.object_id )
from sys.procedures p 
where Object_definition(p.object_id) LIKE '%UPDATE%'
```

### Search through stored functions
```sql
SELECT OBJECT_NAME(OBJECT_ID) "View Name",
	OBJECT_DEFINITION(OBJECT_ID) "View Text"
FROM INFORMATION_SCHEMA.ROUTINES
WHERE ROUTINE_DEFINITION LIKE '%blah%' AND ROUTINE_TYPE = 'FUNCTION'
```

### Search through stored views
```sql
SELECT OBJECT_NAME(OBJECT_ID) "View Name",
	OBJECT_DEFINITION(OBJECT_ID) "View Text"
FROM sys.views
WHERE OBJECT_DEFINITION(OBJECT_ID) LIKE '%blah%'
```

## Special var's/functions

[`@@rowcount`](https://learn.microsoft.com/en-us/sql/t-sql/functions/rowcount-transact-sql?view=sql-server-ver17) Returns the number of rows affected by the last statement
[`SCOPE_IDENTITY()`](https://learn.microsoft.com/en-us/sql/t-sql/functions/scope-identity-transact-sql?view=sql-server-ver17) Returns the last identity value inserted into an identity column in the same scope

## Types
`uniqueidentifier`16-byte GUID [uniqueIdentitfyer](https://learn.microsoft.com/en-us/sql/t-sql/data-types/uniqueidentifier-transact-sql?view=sql-server-ver17)

## Tsql jobs
- [add job](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-add-job-transact-sql?view=sql-server-ver17)
- [add step to a job](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-add-jobstep-transact-sql?view=sql-server-ver17)
- [add schedule to a job](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-add-jobschedule-transact-sql?view=sql-server-ver17)
- [add job to server](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-add-jobserver-transact-sql?view=sql-server-ver17)

## Insert

```sql
INSERT INTO Production.UnitMeasure  
VALUES 
	(N'FT2', N'Square Feet ', '20080923'), 
	(N'Y', N'Yards', '20080923'), 
	(N'Y3', N'Cubic Yards', '20080923');
```

## Insert With Select

```sql
INSERT INTO dbo.EmployeeSales 
SELECT 'SELECT', sp.BusinessEntityID, c.LastName, sp.SalesYTD 
FROM Sales.SalesPerson AS sp 
INNER JOIN Person.Person AS c ON sp.BusinessEntityID = c.BusinessEntityID WHERE sp.BusinessEntityID LIKE '2%' 
ORDER BY sp.BusinessEntityID, c.LastName;
```

## Declare Function
functions can be scalar valued (returns a single value), or table valued (returns a table)

###### Scalar Value

```sql
CREATE FUNCTION CtrAmount ( @Ctr_Id int(10) )
  RETURNS MONEY
  AS
  BEGIN
      DECLARE @CtrPrice MONEY
        SELECT @CtrPrice = SUM(amount)
          FROM Contracts
        WHERE contract_id = @Ctr_Id
      RETURN(@CtrPrice)
  END
GO 
```

###### Table Valued

```sql
CREATE FUNCTION function_name (@PRODUCT_ID Int)
  RETURNS @ProductsList Table
    (Product_Id Int,
     Product_Dsp nvarchar(150),
     Product_Price Money )
AS
  BEGIN
    IF @PRODUCT_ID IS NULL
      BEGIN
        INSERT INTO @ProductsList (Product_Id, Product_Dsp, Product_Price)
        SELECT Product_Id, Product_Dsp, Product_Price
        FROM Products
      END
    ELSE
      BEGIN
        INSERT INTO @ProductsList (Product_Id, Product_Dsp, Product_Price)
        SELECT Product_Id, Product_Dsp, Product_Price
        FROM Products
        WHERE Product_Id = @PRODUCT_ID
      END
    RETURN
  END
GO
```

## Execute function
###### scalar valued

```sql
declare @languageId int = 0
exec @languageId = sfn_GetLanguageById @RequestId = 4
select @languageId
```

###### table valued

```sql
select * from tfn_RequestNeedToCreateCernerDoc()
```

## Declare stored procedure

```sql
CREATE PROCEDURE SalesLT.uspGetCustomerCompany
(
    @LastName nvarchar(50) = NULL, -- default value
    @FirstName nvarchar(50) = NULL,
    @CompanyUserId int output -- output value this is how you can return values
)
AS
BEGIN
    -- SET NOCOUNT ON added to prevent extra result sets from
    -- interfering with SELECT statements.
    SET NOCOUNT ON

    -- Insert statements for procedure here
    SELECT FirstName, LastName, CompanyName
       FROM SalesLT.Customer
       WHERE FirstName = @FirstName AND LastName = @LastName;
    
    -- set output parameters in any select
    select @CompanyUserId = c.CompanyUserId
    from SalesLt.Company c
    where c.Id = 1
END
GO
```

## Execute stored procedure

```sql
-- declare the output variable
DECLARE @MyOutputParameter INT;

-- execute the stored procedure without parameter's names
EXEC my_stored_procedure 'param1Value', @MyOutputParameter OUTPUT

-- or execute the stored procedure with parameter's names
EXEC my_stored_procedure @param1 = 'param1Value', @myoutput = @MyOutputParameter OUTPUT

-- see output
select @MyOutputParameter
```

## Declare temporary Tables

```sql
DECLARE @Items TABLE 
( 
	Id INT NOT NULL, 
	NameValue NVARCHAR(100)
);

-- or

CREATE TABLE #TempItems 
(
	Id INT NOT NULL, 
	NameValue NVARCHAR(100)
);
```

## Hierarchical queries.

```sql
WITH cte_name ( column_name [ ,...n ] )
AS
(
    CTE_query_definition -- Anchor member is defined.
    UNION ALL
    CTE_query_definition -- Recursive member is defined referencing cte_name.
)

-- Statement using the CTE
SELECT *
FROM cte_name
```

- Split the CTE expression into `anchor` and `recursive` members.
- Run the `anchor` members creating the first invocation or base result set (`T0`).
- Run the `recursive` members with `Ti` as an input and `Ti + 1` as an output.
- Repeat step 3 until an empty set is returned.
- Return the result set. This is a `UNION ALL` of `T0` to `Tn`.

##### Sample query

```sql
CREATE TABLE dbo.MyEmployees
(
    EmployeeID SMALLINT NOT NULL,
    FirstName NVARCHAR (30) NOT NULL,
    LastName NVARCHAR (40) NOT NULL,
    Title NVARCHAR (50) NOT NULL,
    DeptID SMALLINT NOT NULL,
    ManagerID INT NULL,
    CONSTRAINT PK_EmployeeID PRIMARY KEY CLUSTERED (EmployeeID ASC)
);

INSERT INTO dbo.MyEmployees
VALUES
    (1, N'Ken', N'Sánchez', N'Chief Executive Officer', 16, NULL),
    (273, N'Brian', N'Welcker', N'Vice President of Sales', 3, 1),
    (274, N'Stephen', N'Jiang', N'North American Sales Manager', 3, 273),
    (275, N'Michael', N'Blythe', N'Sales Representative', 3, 274),
    (276, N'Linda', N'Mitchell', N'Sales Representative', 3, 274),
    (285, N'Syed', N'Abbas', N'Pacific Sales Manager', 3, 273),
    (286, N'Lynn', N'Tsoflias', N'Sales Representative', 3, 285),
    (16, N'David', N'Bradley', N'Marketing Manager', 4, 273),
    (23, N'Mary', N'Gibson', N'Marketing Specialist', 4, 16);


WITH DirectReports (ManagerID, EmployeeID, Title, Level)
AS 
(
	SELECT e.ManagerID,
	           e.EmployeeID,
	           e.Title,
	           0 AS Level
	FROM dbo.MyEmployees AS e
	WHERE ManagerID IS NULL
	UNION ALL
	-- Recursive member definition
	SELECT e.ManagerID,
	       e.EmployeeID,
	       e.Title,
	       Level + 1
	FROM dbo.MyEmployees AS e
	     INNER JOIN DirectReports AS d
	         ON e.ManagerID = d.EmployeeID -- ensure this condition terminates at some point
)
SELECT ManagerID,
       EmployeeID,
       Title,
       Level
FROM DirectReports
```

## Access Next row and Previous rows in results

`lag` and `lead` allow you to look behind/foreword in results set.
both require an `over` clause

```sql
SELECT LAG(word) OVER (ORDER BY ID) AS PreviousWord,
	word,
	LEAD(word) OVER ( ORDER BY ID ) AS NextWord
FROM words;
```

## IF statements

```sql
IF @quantity > 0
BEGIN
    PRINT 'In stock';
END
ELSE
BEGIN
    PRINT 'Out of stock';
END;
```