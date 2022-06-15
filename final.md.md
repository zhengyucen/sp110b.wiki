# 期末作業

# 郵件系統

#### 之前舊有嘗試python使用郵件系統並成功,但因為google政策改變導致原本的使用方法會發生錯誤
#### 所以找了解決方法和新的寫法

### 成功畫面
![image](https://user-images.githubusercontent.com/71420164/173776159-8822cf3c-8b6a-41ae-a15b-d9b714316989.png)

```{r}
from flask import Flask
from flask_mail import Mail, Message

app = Flask(__name__)
mail= Mail(app)

app.config['MAIL_SERVER']='smtp.gmail.com'
app.config['MAIL_PORT'] = 465
app.config['MAIL_USERNAME'] = 'lol667980@gmail.com'
app.config['MAIL_PASSWORD'] = 'pybtkizahdzyhwpi'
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
#### 這次是使用flask-mail進行寄送,主要是在密碼部分
