# 基礎SQL查詢

* 這個查詢會返回所有在 2023年10 月份或之後開始的課程資訊。
```
SELECT * FROM  course WHERE YEAR(`CourseBTime`) = 2023 AND MONTH(`CourseBTime`) >= 10;

```

* 查詢 2023/9 月分資料
```
SELECT *
FROM `course`
WHERE YEAR(`CourseBTime`) = 2023 AND MONTH(`CourseBTime`) = 9
```

* 列出筆數

```
SELECT COUNT(*) AS TotalCount
FROM `course`
WHERE YEAR(`CourseBTime`) = 2023 AND MONTH(`CourseBTime`) = 9
```

* 一次列出
```
SELECT 
    SUM(CASE WHEN YEAR(`ExTime`) = 2023 AND MONTH(`ExTime`) = 9 THEN 1 ELSE 0 END) AS SeptemberCount,
    SUM(CASE WHEN YEAR(`ExTime`) = 2023 AND MONTH(`ExTime`) = 10 THEN 1 ELSE 0 END) AS OctoberCount,
    SUM(CASE WHEN YEAR(`ExTime`) = 2023 AND MONTH(`ExTime`) = 11 THEN 1 ELSE 0 END) AS NovemberCount,
    SUM(CASE WHEN YEAR(`ExTime`) = 2023 AND MONTH(`ExTime`) = 12 THEN 1 ELSE 0 END) AS DecemberCount
FROM `exercise`
WHERE YEAR(`ExTime`) = 2023 AND MONTH(`ExTime`) IN (9, 10, 11, 12)
```

* 列出指定月分的特定欄位

```
SELECT CourseNO
FROM exercise
WHERE YEAR(ExTime) = 2023 AND MONTH(ExTime) IN (9, 10, 11, 12);
```
```
SELECT COUNT(*) AS TotalCount
FROM exercise
WHERE YEAR(ExTime) = 2023 AND MONTH(ExTime) IN (9, 10, 11, 12);
```

* 關連另一張表查詢
```
SELECT c.SchoolID
FROM exercise e
JOIN classes c ON e.ClassID = c.ClassID
WHERE YEAR(e.ExTime) = 2023 AND MONTH(e.ExTime) IN (9, 10, 11, 12);
```

* 關連，並去掉重覆的部分

```
SELECT DISTINCT m.SchoolID
FROM exercise e
JOIN answerinfo ai ON e.ExNO = ai.ExNO
JOIN member m ON ai.MemberID = m.MemberID
WHERE YEAR(e.ExTime) = 2023 AND MONTH(e.ExTime) IN (9, 10, 11, 12);
```

* 列出id關連的名稱

```
SELECT DISTINCT si.SchoolID, si.SchoolName
FROM exercise e
JOIN course ON e.CourseNO = course.CourseNO
JOIN schoolinfo si ON course.SchoolID = si.SchoolID
WHERE YEAR(e.ExTime) = 2023 AND MONTH(e.ExTime) >= 11;
```

* 查詢資料庫大小

```
SELECT table_schema AS "Database", 
ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" 
FROM information_schema.tables 
GROUP BY table_schema;
```
