

--เตรียมข้อมูลที่มีค่า Null 
Insert into Empioyees(FirstName, UserName,Password)
values ('มะนาว','Marnal','120')

Insert into Empioyees(FirstName, UserName,Password)
values ('ไอซ์','','Ice','954')

--ต้องการข้อมูลของพนังงาที่ยังไม่ทราบนามสกุล
Select*from Employees
where LasName is null or lasrname =''
--ต้องการคำนำหน้าชื่อนามสกุลขอบงพนักงานทุกคนและอยู่ในช่องเดียวกัน
Select Titele+FirstName+''+lastname as ชื่อนามสกุลพนักงาน
from Employees

Select FirstName+''+Lastname as
from Emplyees
------------------------------------------------
--กรณีเงื่ยนไขเป็นวันที่
Select * from Receipts
where ReceiptData <'2013/02/10' --ตรงตามวัน

Select * from Receipts
where ReceiptData <'2013/02/10' --ก่อนวันที่

Select * from Receipts
where ReceiptData between '2013/02/01' and '2013-02-07'
--ใช้ Funtion Year(), Month() มาช่วงเงื่อนไง
Select * from Receipts
where year(ReceiptData) = 2013   --ปี 2013 ทั้งหมด

Select * from Receipts
where year(ReceiptData) = 2013 and month(ReceiptData)=2


Select PropuctID, ProductName, UnitPrice, UnitsInStock
from products
order by UnitPrice desc

Select *from products
order by CategoryID

select top(3) * from products
order by UnitsInStock


