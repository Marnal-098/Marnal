--เตรียมข้อมูลที่มีค่า Null 
INSERT INTO Employees(FirstName, UserName, Password)
VALUES ('มะนาว', 'Marnal', '120');

INSERT INTO Employees(FirstName, UserName, Password)
VALUES ('ไอซ์', 'Ice', '954');

--ต้องการข้อมูลของพนักงานที่ยังไม่ทราบนามสกุล
SELECT * FROM Employees
WHERE LastName IS NULL OR LastName = '';

--ต้องการคำนำหน้าชื่อนามสกุลของพนักงานทุกคนและอยู่ในช่องเดียวกัน
--ใช้ ISNULL ครอบเพื่อไม่ให้ค่า NULL ทำให้ผลลัพธ์กลายเป็นค่าว่าง
SELECT ISNULL(Title, '') + ' ' + FirstName + ' ' + ISNULL(LastName, '') AS ชื่อนามสกุลพนักงาน
FROM Employees;

SELECT FirstName + ' ' + ISNULL(LastName, '') AS ชื่อนามสกุล
FROM Employees;

------------------------------------------------
--กรณีเงื่อนไขเป็นวันที่
SELECT * FROM Receipts
WHERE ReceiptDate = '2013-02-10'; --ตรงตามวัน

SELECT * FROM Receipts
WHERE ReceiptDate < '2013-02-10'; --ก่อนวันที่

SELECT * FROM Receipts
WHERE ReceiptDate BETWEEN '2013-02-01' AND '2013-02-07';

--ใช้ Function Year(), Month() มาช่วยเงื่อนไข
SELECT * FROM Receipts
WHERE YEAR(ReceiptDate) = 2013; --ปี 2013 ทั้งหมด

SELECT * FROM Receipts
WHERE YEAR(ReceiptDate) = 2013 AND MONTH(ReceiptDate) = 2;


SELECT ProductID, ProductName, UnitPrice, UnitsInStock
FROM Products
ORDER BY UnitPrice DESC;

SELECT * FROM Products
ORDER BY CategoryID;

SELECT TOP (3) * FROM Products
ORDER BY UnitsInStock;
