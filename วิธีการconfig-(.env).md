# Config `/.env`
ค่า env ทั้งหมด
```.env
ADMIN_USERNAME = #*บังคับ: ใส่กรณียังไม่มีข้อมูล account ในฐานข้อมูล
ADMIN_PASSWORD = #*บังคับ: ใส่กรณียังไม่มีข้อมูล account ในฐานข้อมูล

SECRETKEY =  #ไม่บังคับ: แต่ถ้าใส่ต้องเป็นตัวอักขระความยาว32ตัว | ค่าเริ่มต้น : kakakakakakakakakakakakakakakaku
DB_PATH =  #ไม่บังคับ: ควรใส่เป็น absolute path | ค่าเริ่มต้น : path.join(__dirname,'server/database/db.db'))


SHOW_DEBUG = # true or false
WEB_SERVER_HEALTH_URL = #กำลังทำ
STEAMING_SERVER_HEALTH_URL = #กำลังทำ
```
ค่า env ที่จำเป็น (เฉพาะ run dev เท่านั้น)
```.env
ADMIN_USERNAME = admin #*บังคับ: ใส่กรณียังไม่มีข้อมูล account ในฐานข้อมูล
ADMIN_PASSWORD = admin123 #*บังคับ: ใส่กรณียังไม่มีข้อมูล account ในฐานข้อมูล
```