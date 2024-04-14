
## Streaming Server
ref : [@Krit789](https://github.com/Krit789)
1. โหลดไฟล์ image.tar
   https://kmitlthailand-my.sharepoint.com/personal/65070030_kmitl_ac_th/_layouts/15/onedrive.aspx?id=%2Fpersonal%2F65070030%5Fkmitl%5Fac%5Fth%2FDocuments%2FYear2%2FSemester%202%2FComputer%20Network%20Infranstructure%2FProject%20Stream%2Fnginx%2Dcni%2Etar&parent=%2Fpersonal%2F65070030%5Fkmitl%5Fac%5Fth%2FDocuments%2FYear2%2FSemester%202%2FComputer%20Network%20Infranstructure%2FProject%20Stream&ga=1
2. ขั้นที่1โหลด image
   ```bash
   docker nginx load --input <path/docker_image.tar>
   ```
   Ex.
   ```bash
   sudo docker nginx load --input nginx-cni.tar
   ```
3. รัน docker container จาก image

   <img width="550" alt="image" src="https://github.com/SupaschaiPh/Norwor/assets/112678332/312ae58b-f841-4128-91c4-149c694ec964">
   <img width="550" alt="image" src="https://github.com/SupaschaiPh/Norwor/assets/112678332/58757e85-820c-4b12-b6c5-b6521b4752ae">

   ```bash
   docker run -p 80:80/tcp -p 1935:1935/tcp -v "./nginx.conf:/usr/local/nginx/conf/nginx.conf:ro" <image_name/image_id>
   ```
   * `docker run`: เริ่มต้นคำสั่งเพื่อสร้างและรันคอนเทนเนอร์ Docker จาก image ที่ระบุ
   * `-p 80:80/tcp -p 1935:1935/tcp`: กำหนดการแมปพอร์ต (port mapping) ในคอนเทนเนอร์ Docker โดย 
     * `-p 80:80/tcp` คือการแมปพอร์ต 80 ของโฮสต์ไปยังพอร์ต 80 ของคอนเทนเนอร์ (สำหรับการใช้งาน HTTP) 
     * `-p 1935:1935/tcp` คือการแมปพอร์ต 1935 ของโฮสต์ไปยังพอร์ต 1935 ของคอนเทนเนอร์ (สำหรับการใช้งาน RTMP)
   * `-v "./nginx.conf:/usr/local/nginx/conf/nginx.conf:ro"`: กำหนดการแมปไดเรกทอรี (volume mapping) เพื่อให้เข้าถึงไฟล์ `nginx.conf` ในโฮสต์และเชื่อมต่อกับไฟล์ `nginx.conf` ในคอนเทนเนอร์ โดย `./nginx.conf` คือตำแหน่งของไฟล์ `nginx.conf` ในโฮสต์ และ` /usr/local/nginx/conf/nginx.conf` คือตำแหน่งของไฟล์ `nginx.conf` ในคอนเทนเนอร์ ตัวเลือก `:ro` หมายถึงการกำหนดให้เป็นโหมดอ่านอย่างเดียว (read-only) สำหรับไฟล์ในคอนเทนเนอร์ เพื่อป้องกันการเปลี่ยนแปลงจากภายนอกคอนเทนเนอร์
   * `<image_name/image_id>`: ชื่อหรือ ID ของ image ที่จะใช้สร้างคอนเทนเนอร์

   Ex.
   ```bash
   sudo docker run -p 80:80/tcp -p 1935:1935/tcp -v "./nginx.conf:/usr/local/nginx/conf/nginx.conf:ro" nginx-cni
   ```