# 期末作業

# 郵件系統

#### 之前就有嘗試python使用郵件系統並成功,但因為google政策改變導致原本的使用方法會發生錯誤
#### 所以找了解決方法並使用


### flask內建的mail
```{r}
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)
mail= Mail(app)

app.config['MAIL_SERVER']='smtp.gmail.com'
app.config['MAIL_PORT'] = 465
app.config['MAIL_USERNAME'] = 'lol667980@gmail.com'
app.config['MAIL_PASSWORD'] = '16碼安全碼'
app.config['MAIL_USE_TLS'] = False
app.config['MAIL_USE_SSL'] = True
mail = Mail(app)

@app.route("/")
def index():
   msg = Message('Hello', sender = 'lol667980@gmail.com', recipients = ['zxc110810@gmail.com'])
   msg.body = "Hello Flask message sent from Flask-Mail"
   mail.send(msg)
   return "Sent"

if __name__ == '__main__':
   app.run()
```
### 成功畫面
![image](https://user-images.githubusercontent.com/71420164/173776159-8822cf3c-8b6a-41ae-a15b-d9b714316989.png)

### email.message+smtplib
```{r}
import email.message
import smtplib

msgg=email.message.EmailMessage()
msgg["From"]="lol6679800@gmail.com" # 寄件帳號
msgg["To"]="zxc110810@gmail.com"    # 收件帳號
msgg["Subject"]="測試"              # 主旨
msgg.set_content("測試成功")
server=smtplib.SMTP_SSL("smtp.gmail.com",465)   #ssl連線
server.login("lol667980@gmail.com","16碼安全碼") #寄件帳號密碼
server.send_message(msgg)
server.close()
```
### 成功畫面
![image](https://user-images.githubusercontent.com/71420164/173777541-ce69b61c-002e-4160-9bdb-668f049ad8f7.png)

#### 密碼部分因為安全疑慮所以就不附在程式碼中

### 原本的做法google不支援
![image](https://user-images.githubusercontent.com/71420164/173783248-8e12acb3-8364-44ea-9441-9fa0bab44d41.png)

#### 新的做法:設定應用程式密碼
#### 1.前往Google 帳戶。
#### 2.選取 [安全性]。
#### 3.選取「登入 Google」底下的 [應用程式密碼]。需要登入。
#### 4.選擇底部的 [選取應用程式] 並選擇mail 下一步 選擇 wimdows  下一步 選取 [產生]。
#### 5.應用程式密碼是指裝置上黃色列中的 16 位數代碼。

### 之後在程式碼的密碼部分代入應用程式密碼就行了