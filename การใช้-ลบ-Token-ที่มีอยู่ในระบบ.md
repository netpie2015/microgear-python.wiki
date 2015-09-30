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
เป็นการลบ Token ที่เคยขอไว้ และขอ Token ใหม่