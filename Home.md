# วิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration) 

## <a name="วิธีการติดตั้งโปรแกรม Jenkins สำหรับ Windows OS."></a>Installing :computer:

ก่อนที่จะทำการติดตั้ง ***Jenkins*** ต้องเช็คก่อนว่าที่เครื่องของเรามี ***Java Version*** ไหนโดยเปิดที่ Command Prompt แล้วพิมพ์`java -version`ถ้าไม่มีก็ให้ลง Java ก่อนที่จะทำการติดตั้ง

```sh
$ java -version
```

1. ให้ไปดาวน์โหลดไฟล์ `image Generic Java package(.war)` สำหรับเริ่ม Service Jenkins ที่ลิงก์ [Jenkins Download](https://www.jenkins.io/download/)    
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk00.jpg|width=500px]]   


2. หลังจากที่โหลดไฟล์ `Generic Java package(.war)` มาแล้ว เราจะทำการรันโดยใช้ Java ที่ได้ติดตั้งไปแล้ว โดยจะรันโดยใช้คำสั่ง `java -jar jenkins.war`

```sh
$ java -jar jenkins.war
```   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk01.jpg|width=500px]]   
และเมื่อรันเสร็จแล้วเราก็จะได้ Initial Admin Password มา   
 

3. ให้ไปที่ลิงก์ http://localhost:8080 จะขึ้นเป็นหน้าแบบนี้มา   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk02.jpg|width=500px]]   
แล้วให้เราใส่ Initial Admin Password ที่ได้มาลงไป   
 

4. เมื่อใส่รหัสไปแล้วจะขึ้นเป็นหน้านี้ โดยในที่นี้จะเลือกที่แนะนำมาเลย `Install suggested plugins`   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk03.jpg|width=500px]]   
  
และก็จะขึ้นหน้า Create First Admin User ขึ้นมา   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk05.jpg|width=500px]]   


5. กรอกข้อมูลของเราและกด `Save and Continue`   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk06.jpg|width=500px]]   

และจะขึ้นตามลำดับ   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk07.jpg|width=500px]]   
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk08.jpg|width=500px]]   


6. และก็ขึ้นหน้าตามนี้ เป็นการลงเรียบร้อย     
[[https://github.com/Phithayarat42/Assignment-1/blob/master/image_jenkins/jk09.jpg|width=900px]]     

