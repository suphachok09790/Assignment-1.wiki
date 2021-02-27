 
# การ Config Jenkins ให้สามารถ Pull code จาก GitHub ได้แบบอัตโนมัติ 
### 1. กดเลือกเมนู New Item และตั้งชื่อ Item จากนั้นกดเลือกFreestyle Project แล้วกด OK
![](https://github.com/suphachok09790/Assignment-1/blob/main/image_jenkins/2.PNG  )

***

### 2.ต่อมาจะเจอกับหน้า Setting โดยตรงหัวข้อที่เป็น Source Code Management กดเลือก git และใส่ที่อยู่ repository ที่ต้องการ pull
![](https://github.com/suphachok09790/Assignment-1/blob/main/image_jenkins/3.PNG)

***
### 3.เลื่อนลงมาที่เมนู Build Triggers และกดเลือก Poll SCM จากนั้นใส่ * 5 ตัวเพื่อตรวจเช็ค repository ทุกๆนาทีหากมีการเปลี่ยนแปลงใน repository ก็จะทำการ pull code โดยอัตโนมัติ
![](https://github.com/suphachok09790/Assignment-1/blob/main/image_jenkins/4.PNG)

***
### 4.กด Build Now เพื่อทำการ pull code ทันที
![](https://github.com/suphachok09790/Assignment-1/blob/main/image_jenkins/5.PNG)

***
### 5.สามารถเช็คได้ว่า code ที่ถูก pull มาแล้วได้ที่เมนู Workspace 
![](https://github.com/suphachok09790/Assignment-1/blob/main/image_jenkins/6.PNG)