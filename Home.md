# [Assignment#1] DevOps and CI/CD

ลงมือติดตั้งและตั้งค่าสิ่งที่ศึกษาทั้งหมดในข้อที่ 5 ในเครื่องของตนเองหรือเครื่องในห้อง Lab พร้อมกับ Capture หน้าจอแต่ละขั้นตอนเก็บไว้ในโฟลเดอร์ image_jenkins จากนั้นเขียนขั้นตอนที่ดำเนินการไปทั้งหมด (Step-by-step) พร้อมใช้ภาพประกอบจาก image_jenkins ลงใน Wiki ของ Repository Assignment-1 ที่สร้างขึ้นบน GitHub Note: ใช้ Markdown ช่วยในการจัด format ให้สวยงามได้

## สิ่งที่ต้องทำ
**1. ติดตั้ง java jdk**
*  คลิกที่ https://www.oracle.com/java/technologies/javase-jdk15-downloads.html เพื่อดาวโหลดJava SE Development Kit 15.0.2 ให้ตรงระบบปฏิบัติการณ์ที่ต้องการ
*  คลิกไฟล์ที่ดาวโหลดมาจากนั้นกด Next จนติดตั้งเสร็จ และกด close

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/01.PNG)

**2. วิธีการติดตั้ง Jenkins**
* คลิกที่https://www.jenkins.io/download/ เลือกระบบปฏิบัติการณ์ที่ต้องการ จากนั้่นดาวโหลด
![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/02.PNG)

* คลิกที่ไฟล์ที่ดาวโหลดจากนั้นกด Next และดาวน์โหลดจนเสร็จสิ้น
* หลังจากติดตั้งเรียบร้อยแล้วจะปรากฏหน้าต่างบนบราวเซอร์ที่ URL เป็น http://localhost:8080 เพื่อให้Unlock Jenkins ด้วย Initial Administrator password ซึ่ง Jenkins จะกำหนด Location ให้การเก็บพาสเวิร์ดดังกล่าวให้ทราบ
* เปิด Explorer ไปยัง Location ของ Initial Administrator password ที่ได้จากขั้นตอนที่ 6 และคัดลอกพาสเวิร์ดดังกล่าวมาใส่ให้เรียบร้อย แล้วกด Continue

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/03.PNG)
* จากเลือก Install suggested plugins เพื่อติดตั้ง Plugins ที่จำเป็นสำหรับการใช้งาน Jenkins
* รอจนเสร็จ
* ตั้ง Username และพาสเวิร์ดที่ต้องการ กด Save and Continue

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/Capture1.PNG)
* ตั้ง URL ในการ Access Jenkins หากไม่มี สามารถใช้ http://localhost:8080/ ได้ แล้วกด Save and Finish

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/2.PNG)
* เมือติดตั้งเสร็จจะขึ้นหน้าจอตามนี้

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/4.PNG)


***








***
