# 基礎SQL查詢


* 查詢 2023/9 月分資料
```
SELECT *
FROM `course`
WHERE YEAR(`CourseBTime`) = 2023 AND MONTH(`CourseBTime`) = 9
```