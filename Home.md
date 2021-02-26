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

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/3.PNG)


***

**3. ตั้งค่า Jenkins ให้สามารถรันการทดสอบด้วย Robot Framework ได้**

* เปิดบราวเซอร์ไปที่ Jenkins URL (Default URL คือ http://localhost:8080/) แล้ว Login ด้วย Username และพาสเวิร์ดที่ตั้งไว้จะขึ้นหน้าจอดังนี้ 

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/4.PNG)

* เลือก Manage Jenkins > Manage Plugins > Available

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/5.PNG)

* Search หา Robot Framework plugin ที่ช่อง Filter และ Select checkbox ด้านหน้า Plugin ดังกล่าว แล้วเลือก Download now and install after restart

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/6.PNG)

* เมื่อ Install เสร็จก็ให้Restart Jenkins Server โดยการไปที่ URL localhost:8080/restart แล้วเลือก Yes

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/7.PNG)

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/8.PNG)


***
**4. Jenkins สามารถ Pull code จาก GitHub ได้ **
* เลือก new item ตั้งชื่อ และเลือก Freestyle project

![](https://github.com/AnusaraP/Assignment-1/blob/main/image_jenkins/c1.PNG)

* กำหนด source Code Management โดยใช้ URL git ที่ต้องการ กดApply และ save

![](https://github.com/AnusaraP/Assignment-1/blob/main/image_jenkins/c2.PNG)


***
**5. Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ**
* เลือก new item ตั้งชื่อ และเลือก pipeline

![](https://github.com/AnusaraP/Assignment-1/blob/main/image_jenkins/p1.PNG)

* เลือก Pipeline กดApply และ save

![](https://github.com/AnusaraP/Assignment-1/blob/main/image_jenkins/p2.PNG)

***

**6. ติดตั้งและตั้งค่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้**

* เลือก New Item จากนั้นตั้งชื่อที่ต้องการจะสร้าง เช่น Demo Robot Framework

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/9.PNG)

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/10.PNG)

* จากนั้นตั้งชื่อ Job ที่ต้องการจะสร้าง เช่น Demo Robot Framework

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/11.PNG)

* กำหนด source Code Management โดยใช้ URL git ที่ต้องการ กดApply และ save

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/12.PNG)

* เพิ่มคำสั่งให้ Jenkins รันการทดสอบ ส่วนการ Build ให้เลือก Add build step > Execute Windows batch command จากนั้นเพิ่ม Command “robot .” เข้าไป

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/13.PNG)

* เพิ่มคำสั่งการแสดงผลให้กับ Job นี้ โดยเพิ่ม Publish Robot Framework Test Results

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/14.PNG)

* เพิ่มคำสั่งการแสดงผลให้กับ Job นี้ โดยเพิ่ม Publish Robot Framework Test Results เข้าไปภายใต้
Post-build Actions แล้วตั้งค่าดังนี้
**Directory of Robot output:** .
**Output xml name:** **/output*.xml
**Report html name:** **/report*.html
**Log html name:** **/log*.html
**Other file to copy:** **screenshot*.jpg
**Enable cache: checked**
**Threshold for build result:** 100.0 และ 100.0
**Use threshold for critical tests only:** checked

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/15.PNG)

* กด Apply และ Save Job จากนั้นรันการทดสอบด้วยการกด Build now

![](https://github.com/AnusaraP/Assignment-1/blob/ed25f730f84b07276f4c4513fe50a952996d7fdd/image_jenkins/16.PNG)

