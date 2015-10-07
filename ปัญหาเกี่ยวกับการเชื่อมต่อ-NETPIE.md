การเชื่อมต่อกับ NETPIE เพื่อที่จะทำการติดต่อสื่อสารระหว่าง microgear ที่มี App ID เดียวกัน ใน Library ของ Python เราจะมีการแสดงผลการเชื่อมต่อใน debug ทาง `STDOUT` 

```python
$ python app.py
01/10/2015 03:56:54 AM DEBUG    Check stored token.
01/10/2015 03:56:54 AM DEBUG    Requesting a request token.
01/10/2015 03:56:54 AM DEBUG    Already has request token.
01/10/2015 03:56:54 AM DEBUG    Requesting an access token.
01/10/2015 03:56:56 AM DEBUG    Connected with result code 0
Now I am connected with netpie
01/10/2015 03:56:56 AM DEBUG    Auto subscribe /<App ID>/gearname/doraemon
01/10/2015 03:56:56 AM DEBUG    Auto subscribe /<App ID>/mails
01/10/2015 03:56:56 AM DEBUG    Auto subscribe /&id/<token>/#
```

จากตัวอย่างผลการทำงานของ app.py จะสังเกตได้ว่ามีบรรทัด debug ที่บอกสถานะการเชื่อมต่อกับ NETPIE 

```python
01/10/2015 03:56:56 AM DEBUG    Connected with result code 0
````

โดยผลจากการเชื่อมต่อจะมีหลายสถานะ  ระบุผ่าน ``result code`` และอื่นๆ ได้แก่
* 0 : การเชื่อมต่อสำเร็จ
* 1 : Incorrect protocol version.
* 2 : Invalid client identifier.
* 3 : Server unavailable.
* 4 : Bad username or password.
* 5 : Not authorised.
* Unknown reason


เมื่อการเชื่อมต่อเกิดปัญหาที่ไม่สามารถติดต่อกับ NETPIE ได้ ซึ่งเรียกเหตุการณ์นี้ว่า **reject** เช่น  Connected with result code 1-5 และ Unknown reason เป็นต้น ในกรณีนี้สามารถสร้าง function callback ``on_error(reject);`` เพื่อให้ทราบถึงปัญหาการเชื่อมต่อได้ 

```python
def callback_reject(msg) :
    print msg
    print "Script exited"
    exit(0)
client.on_reject = callback_reject
```

จากโค้ดข้างต้นเห็นได้ว่า เมื่อเกิดเหตุการณ์ reject จะมีการเรียกฟังก์ชั่น ``callback_reject(msg)`` ทำงานอัตโนมัติ ทำการ ปริ้น message สถานะ และจบการทำงานของโปรแกรม โดยเมื่อเขียนโปรแกรมเสร็จสมบูรณ์ จะได้ app.py ในลักษณะนี้

```python
import microgear.client as client
import time
from sys import exit

gearkey = <gearkey>
gearsecret =  <gearsecret>
appid = <appid>

client.create(gearkey,gearsecret,appid,{'debugmode': True})

def connection():
    print "Now I am connected with netpie"

def subscription(topic,message):
    print topic+" "+message

def callback_reject(msg) :
    print msg
    print "Script exited"
    exit(0)

client.on_reject = callback_reject
client.setname("doraemon")
client.on_connect = connection
client.on_message = subscription
client.subscribe("/mails")
client.connect(True)

```


 
