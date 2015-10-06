การลบ token ที่เคยขอไว้ และขอ token ใหม่ ทำได้โดยเรียกใช้ฟังก์ชั่น resettoken() จะเป็นการลบ token cache บน microgear และมีการขอ token ใหม่  เพื่อที่จะใช้ในการ connect ครั้งต่อไป ในขั้นตอนการรีเซตจะส่งคำสั่ง revoke ไปที่ cloud ก่อนเสมอ ทำให้ token ที่โดน reset ถูกเปลี่ยนเป็น token ใหม่ สามารถติดตาม Token ได้ที่ [Key management](https://netpie.io/keys-generate/)

```python
client.resettoken()
```

และเมื่อเขียนโปรแกรมเสร็จสมบูรณ์ จะได้ app.py ในลักษณะนี้

```python
import microgear.client as client
import time

gearkey = <gearkey>
gearsecret =  <gearsecret>
appid = <appid>

client.create(gearkey,gearsecret,appid,{'debugmode': True})

def connection():
  client.chat("htmlgear","Hello from python")
  print("Now I am connected with netpie")

def present(topic,message):
  print(message)

client.setname("doraemon")
client.on_connect = connection
client.on_message = present
client.subscribe("/mails")
client.resettoken()
client.connect(True)
```

ตัวอย่างผลการทำงาน app.py จากการ reset token

```python
$ python app.py
06/10/2015 11:06:24 AM INFO     Starting new HTTP connection <1>: gearauth.netpie.io
06/10/2015 11:06:31 AM DEBUG    "GET /api/revoke/<token>/<revoke code> HTTP/1.1" 200 7
06/10/2015 11:06:31 AM DEBUG    Check stored token.
06/10/2015 11:06:31 AM DEBUG    Requesting a request
06/10/2015 11:06:31 AM DEBUG    Already has request
06/10/2015 11:06:31 AM DEBUG    Requesting an access
06/10/2015 11:06:39 AM DEBUG    Connected with resul
Now I am connected with netpie
06/10/2015 11:06:39 AM DEBUG    Auto subscribe /<App ID>/gearname/doraemon
06/10/2015 11:06:39 AM DEBUG    Auto subscribe /<App ID>/gearname/doraemon
06/10/2015 11:06:39 AM DEBUG    Auto subscribe /&id/<token>/#
/<App ID>/gearname/doraemon Hello world.1444104401
```