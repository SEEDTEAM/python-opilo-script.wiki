# **طریقه استفاده از پلاگین ها**


## **1- TeleSeed**

```bash
cd TeleSeed/plugins
git clone https://github.com/SEEDTEAM/python-opilo-script.git
mv python-opilo-script/opilo-sms.py .
mv python-opilo-script/opilo-sms.lua .
rm -rf python-opilo-script
```
پلاگین رو در کانفیگ فعال کنید

## **2- Jack**

```bash
cd jack-telegram-bot/plugins
git clone https://github.com/SEEDTEAM/python-opilo-script.git
mv python-opilo-script/opilo-sms.py .
mv python-opilo-script/opilo-sms.moon .
rm -rf python-opilo-script
```
پلاگین رو در کانفیگ فعال کنید




***



به پنل ارسال انبوه اوپیلو رفته و رمز عبور و نام کاربری خود را در بخش وب سرویس پیدا کرده

فایل opilo-sms.py را باز کرده

`nano opilo-sms.py`

واطلاعات خواسته شده در اول فایل را به این صورت پر کنید
```python
opilo_number = "300000000000" #shomare khati ke mikhain bahash sms ersal konid
username = "********" #name karbari
password = "********" #ramze ooboor
```


***

## **فرستادن اس ام اس**

`python3 opilo-sms.py send 09120000000 'Hi !'`

`/sms 09120000000 Hi !`

## **گرفتن اعتبار باقی مانده**

`python3 opilo-sms.py credits`

`/smscredit`