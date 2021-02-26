# การติดตั้ง Jenkins 
1.เริ่มแรกให้ทำการ download jenkin จาก https://jenkins.io/download/ แล้วกด download ที่ Generic Java package(.war)
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/1.PNG)

2.เมื่อโหลดสำเร็จแล้วจะได้ไฟล์ดังนี้
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/2.PNG)

3.เมื่อได้ไฟล์มาแล้วให้เข้าไปที่ cmd ของเครื่อง แล้วทำการย้ายตัวเองไปยังที่ที่ไฟล์อยู่แล้วจึงใช้คำสั่ง
java -jar jenkins.war เพื่อทำการRun jenkins
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/3.PNG)

4.เมื่อกด enter เพื่อรันโค้ดดังกล่าวจะรันดังรูปด้านล่างนี้
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/4.PNG)

5.หลังจากการรันสำเร็จให้สังเกตใน cmd จะพบข้อความดังรูปคือ รหัสสำหรับเข้าหน้า jenkins นั้นเอง
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/5.PNG)

6.ให้ทำการเปิด browser แล้วเข้า http://localhost:8080 เพื่อเข้าหน้าเว็บ jenkins แล้วทำการใส่รหัสที่ได้มาจาก ข้อ 5.
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/6.PNG)

7.หลังจากใส่รหัสแล้ว ให้กด continue จะพบหน้าตามรูปด้านล่างให้ทำการกดรูปแบบการติดตั้งได้ตามใจ
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/7.PNG)

8.หลังจากเลือกเสร็จเรียบร้อยแล้วระบบจะโหลดฟีเจอร์ที่เราได้เลือกไว้จากข้อก่อนหน้านี้ให้รอซักพักเราก็จะอยูที่หน้าเริ่มต้นของ jenkins แล้วดังรูปด้านล่าง
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/8.PNG)

# Pull code จาก GitHub

9.หลังจากที่เราเข้าหน้าหลักของ jenkins ได้ให้ทำการกดไปที่ New Item ก็จะพบกับหน้าด้านล่าง ให้ใส่ชื่อให้เรียบร้อย แล้วกดไปที่ตัวเลือก Freestyle project แล้วกด ok 
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/10.PNG)

10.หลังจากกดปุ่ม ok แล้วจะเด้งมาที่หน้านี้
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/11.PNG)

11.ให้ทำการติ๊กไปที่ Git แล้วกรอก URL ของ Git ที่เราต้องการเชื่อมแล้วใส่ช่อง Branches to build เป็น */main ดังรูปด้านล่าง
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/12.PNG)

12.เลื่อนถึง Build Triggers ให้ติ๊ก Poll SCM แล้วเขียนในช่อง Schedule เป็น * * * * *  แล้วกดที่ปุ่ม Apply และ Save
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/13.PNG)

13.หลังจากที่กด save แล้วจะเด้งมาที่หน้าของ project ให้เราทำการกดไปที่ Build Now เพื่อทำการ Run
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/14.PNG)

14.หลังจาก Run เสร้จแล้ว เราสามารถตรวจสอบผลของการ run ได้โดยกดไปที่ Workspace ถ้าพบว่ามีไฟล์จาก Git เข้ามาแล้วแสดงว่า pull สำเร็จ
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/15.PNG)

# Compile code

15.กดกลับไปที่หน้า Dashboard แล้วกดไปที่ new item เพื่อสร้าง project ใหม่
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/16.PNG)

16.ให้ทำการตั้งชื่อให้เรียบร้อย แล้วกดไปที่ตัวเลือก Pipeline แล้วกด ok
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/17.PNG)

17.จะเข้าสู่หน้า pipeline
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/18.PNG)

18.ให้เลื่อไปยังหัวข้อ Pipeline แล้วจึงใส่โค้ดที่ต้องการรันใน Script แล้วกดไปที่ Apply และ Save
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/19.PNG)

19.ให้เราทำการกดไปที่ Build Now เพื่อทำการ Run
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/20.PNG)

20.หลังจาก run เสร็จให้ทำการเช็คผล โดยกดไปยังคิวของการรันที่เสร็จแล้วกดไปที่ Console Output เพื่อเช็คผลการ run
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/21.PNG)

# ทำงานร่วมกับ Robotframework

21.ให้เตรียม testcase จากไฟล์ robot ให้เรียบร้อย
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/25.PNG)

22.แล้ว upload ไฟล์ดังกล่าวขึ้นใน Git ให้เรียบร้อย
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/26.PNG)

23.ให้กลับมาหน้า Dashboard แล้วกดไปที่ new item เพื่อสร้าง project
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/22.PNG)

24.ให้กรอกชื่อให้เรียบร้อย แล้วกดไปที่ตัวเลือก freestype project แล้วกด ok
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/23.PNG)

25.ให้ใส่ URL ของ Git ที่มีไฟล์ robot ที่ได้ upload ไว้ และเปลี่ยนในช่อง Branch Specifier จาก*/master เป็น */main 
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/24.PNG)

26.ไปที่หัวข้อ Build แล้วกดที่ add build step แล้วกดเลือก command สำหรับ run ที่ต้องการ ให้ใส่คำสั่ง pybot ตามด้วยชื่อไฟล์ robot ที่ upload ไว้ 
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/27.PNG)

27.หลังจากเขียนโค้ดเสร็จให้ไปที่หัวข้อ Post-build Actions แล้วเลือก Publish Robot Framework test results เพื่อให้แสดง Robot Framework Test Result ได้ กด Apply และ Save
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/31.PNG)

27.หลังจากกลับมาที่หน้าของ project ให้กด build Now ให้ทำการรัน ระหว่างการรัน ระบบจะทำตาม test case ที่เราได้เขียนไว้ใน robot ที่ upload ไว้
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/28.PNG)

28.หลังจาก run เสร็จให้ทำการเช็คผล โดยกดไปยังคิวของการรันที่เสร็จแล้วกดไปที่ Console Output เพื่อเช็คผลการ run
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/29.PNG)

# ผลลัพธ์การทดสอบของ Robot framework

29.หลังจาก run เสร็จให้ทำการเช็คผลลัพธ์การทดสอบของ Robot framework โดยกดไปที่ Robot Result เพื่อแสดงหน้า Robot Framework Test Results
![](https://github.com/Phokhin/Assignment-1/blob/main/Assignment-1/image_jenkins/30.PNG)
