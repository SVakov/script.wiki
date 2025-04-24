-- Switch to your test database
USE TestDB;
GO

--------------------------------------------------------------------------------
-- 0) Declare & set the parameter
--------------------------------------------------------------------------------
DECLARE @param1 VARCHAR(50) = 'miami';
GO

--------------------------------------------------------------------------------
-- 1) Capture the stored-proc output
--------------------------------------------------------------------------------
IF OBJECT_ID('tempdb..#ProcResults') IS NOT NULL
    DROP TABLE #ProcResults;

CREATE TABLE #ProcResults (
    KeyCol VARCHAR(50),
    Col1   INT,
    Col2   DATE,
    Col3   INT,
    Col4   VARCHAR(20),
    Col5   VARCHAR(40),
    Col6   INT,
    Col7   VARCHAR(50)
    -- …add every column that both your proc AND your view return…
);

INSERT INTO #ProcResults
EXEC [TheOtherDb]..TheProcedure 
    @param1 = @param1;
GO

--------------------------------------------------------------------------------
-- 2) Capture the view’s output
--------------------------------------------------------------------------------
IF OBJECT_ID('tempdb..#QueryResults') IS NOT NULL
    DROP TABLE #QueryResults;

CREATE TABLE #QueryResults (
    KeyCol VARCHAR(50),
    Col1   INT,
    Col2   DATE,
    Col3   INT,
    Col4   VARCHAR(20),
    Col5   VARCHAR(40),
    Col6   INT,
    Col7   VARCHAR(50)
    -- …same columns & types as #ProcResults…
);

INSERT INTO #QueryResults
SELECT
    KeyCol, Col1, Col2, Col3, Col4, Col5, Col6, Col7
FROM dbo.MyComparisonView    -- ← your actual view name
WHERE YourFilterColumn = @param1;  -- ← the column that the proc also filters by
GO

--------------------------------------------------------------------------------
-- 3) Compare the two result-sets
--------------------------------------------------------------------------------
PRINT '--- Rows returned by proc but NOT by view ---';
SELECT * 
FROM #ProcResults
EXCEPT
SELECT *
FROM #QueryResults;

PRINT '--- Rows returned by view but NOT by proc ---';
SELECT * 
FROM #QueryResults
EXCEPT
SELECT *
FROM #ProcResults;
GO

--------------------------------------------------------------------------------
-- 4) (Optional) Detailed, per-column mismatches
--------------------------------------------------------------------------------
PRINT '--- Detailed mismatches (if any) ---';
SELECT
    COALESCE(p.KeyCol, q.KeyCol) AS KeyCol,
    p.Col1 AS Proc_Col1, q.Col1 AS View_Col1,
    p.Col2 AS Proc_Col2, q.Col2 AS View_Col2,
    p.Col3 AS Proc_Col3, q.Col3 AS View_Col3,
    p.Col4 AS Proc_Col4, q.Col4 AS View_Col4,
    p.Col5 AS Proc_Col5, q.Col5 AS View_Col5,
    p.Col6 AS Proc_Col6, q.Col6 AS View_Col6,
    p.Col7 AS Proc_Col7, q.Col7 AS View_Col7
FROM #ProcResults p
FULL OUTER JOIN #QueryResults q
  ON p.KeyCol = q.KeyCol
WHERE
    ISNULL(p.Col1,  -999)    <> ISNULL(q.Col1,  -999)
 OR ISNULL(CONVERT(varchar(10), p.Col2, 23), '') 
     <> ISNULL(CONVERT(varchar(10), q.Col2, 23), '')
 OR ISNULL(p.Col3,  -999)    <> ISNULL(q.Col3,  -999)
 OR ISNULL(p.Col4, '')       <> ISNULL(q.Col4, '')
 OR ISNULL(p.Col5, '')       <> ISNULL(q.Col5, '')
 OR ISNULL(p.Col6,  -999)    <> ISNULL(q.Col6,  -999)
 OR ISNULL(p.Col7, '')       <> ISNULL(q.Col7, '');
GO

--------------------------------------------------------------------------------
-- 5) Clean up
--------------------------------------------------------------------------------
DROP TABLE #ProcResults;
DROP TABLE #QueryResults;
GO

