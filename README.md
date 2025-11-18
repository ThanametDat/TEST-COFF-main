# CoffeeShopMahidol
For Group Project CoffeShop Fullstack Development

# DTN Coffee Shop Web Application Project
## Project Setup
### 1. Clone Project Repository ลงใน Directory ที่ต้องการ
### 2. ทำการเปิด Terminal 2 Terminal แล้ว cd ไปที่ ... และ ...
### 3. ทำการติดตั้ง module ทั้งหมดที่ระบุในไฟล์ package.json โดยพิม **npm install** ในทั้ง 2 Terminal 

### 4. ตั้งค่า MySQL
- Import file **coffee.sql** ลง MySQL Workbench แล้ว execute ทั้งหมด
- ตั้งค่า User Privillage
  - กดปุ่ม Add Account
  - Username =
  - MySQL_HOST =
  - Password =
  - ตั้งค่า Schema Privillage โดยให้สิทธ์ ... พร้อมเลือกฐานข้อมูล **coffee**

### 5. สร้างไฟล์ .env.local ให้ในไฟล์ มีรายละเอียดดังนัี้
NEXT_PUBLIC_API_URL=http://localhost:5050
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=AIzaSyD-EXAMPLE-KEY-1234567890

### 5.Run Project โดย cd เข้าไปที่ ... และ ... run คำสั่ง **npm start** เพื่อ run server
- frontend จะรัน ที่ port 3000 http://localhost:3000/
- backend จะรัน ที่ port 5050

### 6.API and Webservice testing Guide# TEST-COFF
