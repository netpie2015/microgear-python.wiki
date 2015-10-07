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

โดยผลจากการเชื่อมต่อจะมีหลายสถานะ ระบุผ่าน Connected with result code 0-5 และสถานะอื่นๆ ได้แก่
* 0 : การเชื่อมต่อสำเร็จ
* 1 : Incorrect protocol version.
* 2 : Invalid client identifier.
* 3 : Server unavailable.
* 4 : Bad username or password.
* 5 : Not authorised.
* Unknown reason


 
