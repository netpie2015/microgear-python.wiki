การเชื่อมต่อ NETPIE นั้นระบบจะมีการรักษาความปลอดภัย โดยใช้ Token ในการเชื่อมต่อ เสมือนเป็น Username กับ Password สำหรับการยืนยันตนเพื่อที่จะใช้งาน

ปัญหาเกี่ยวกับ การขอ Token เพื่อให้ทราบถึงปัญหา การแสดงผลใน debug ทาง ``STDOUT`` 

```python
$ python app.py
01/10/2015 03:56:54 AM DEBUG    Check stored token.
01/10/2015 03:56:54 AM DEBUG    Requesting a request token.
01/10/2015 03:56:54 AM WARNING     Request token is not issued, please check your appkey and appsecret.   
```

หรือ สามารถสร้าง function callback ``on_error(msg);``  

```python
def callback_error(msg) :
    print msg
client.on_error = callback_error
```

ปัญหาการขอ Token จะแบ่ง 2 กรณี
* Request token
* Access token

สำหรับการแก้ปัญหานั้น ตรวจสอบ App ID, App Key, App Secret ว่าถูกต้องหรือไม่ และ Token ที่อยุ่ในไฟล์ microgeat.cache ไม่ถูก disable ไว้ โดยสามารถตรวจสอบได้ที่ [Key management](https://netpie.io/keys-generate/)


