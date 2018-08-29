- AWS 계정 생성 후, Amazon Linux(프리티어 t2.micro)새로운 인스턴스 생성  
- ```chmod 400 pem파일_이름.pem``` 명령으로 접근 권한 수정
- ```ssh -i pem파일_이름.pem ec2-user@ip주소``` 로 접속
- 처음 접속시 ```sudo yum update```명령어로 기설치된 서비스 업데이트
- ```sudo yum install python3-pip```으로 pip3 설치
- ```sudo pip3 install virtualenv```명령어로 virtualenv설치
- ```mkdir 프로젝트_폴더_이름``` 프로젝트 폴더 생성
- ```cd 프로젝트_폴더_이름``` 프로젝트 폴더로 이동
- ```virtualenv 가상환경_이름``` 로 가상환경 생성
- ```. 가상환경_이름/bin/activate```로 가상환경 실행(가상환경에 들어가면 셸 프롬프트 앞에 (가상환경_이름)이라고 출력됨
- ```pip3 install Flask```로 Flask 설치
- 가상환경 안에서 ```python -V```를 입력하면 python3 버전이 출력되는것을 확인할 수 있다.(```deactivate```명령어로 가상 환경에서 벗어날 수 있음) 
- ```chmod 711 /home/ec2-user``` 명령으로 해당 계정의 디렉토리에 일반 사용자 실행권한을 줌 
***
- run.py라는 이름의 파일을 생성해 코드를 작성(이름은 꼭 run.py일 필요는 없다)  
```python3
from flask import Flask

app=Flask(__name__)
@app.route('/')

def hello():
 return 'Hello SKT'

if __name__=='__main__':
 app.run(host='0.0.0.0', port=5000, debug=True)
```  
(위 코드에서는 5000번 포트를 사용하고 있기 때문에, EC2 Management Console에서 해당 인스턴스의 인바운드 규칙 편집을 통해 5000번 포트를 개방해줘야 한다.)  
```python run.py```명령어로 실행. (종료는 'Control+C')  
- host='0.0.0.0'는 다른 컴퓨터에서 접속 할 수 있도록 허용하는 부분.
- 실행 후, 해당 인스턴스의 5000번 포트로 접속하면, 위의 코드에 의해 'Hello SKT'라는 문장이 출력됨  
- 'Control+C'로 종료 후 다음으로 넘어가보자.
***
- 이제 간단한 echo server를 만들어보자.
```pyhon3
from flask import Flask, request
app = Flask(__name__)

@app.route("/")
def hello():
    return '<form action="/echo" method="GET"><input name="text"><input type="submit" value="Send Text"></form>'

@app.route("/echo")
def echo():
    return "The input is: " + request.args.get('text', '')


if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000, debug=True)
```  
위의 코드를 echo_test.py라는 파일에 저장했을때, ```python echo_test.py```로 실행시키고 해당 주소의 5000번 포트로 접속 했을 때,  
텍스트를 입력할 수 있는 박스 하나와 그 오른쪽의 전송을 위한 Send Text 버튼을 볼 수 있다.  
텍스트를 입력 후 Send Text 버튼을 누르면 주소창의 URL이 'ip주소:port번호/echo?text=작성한_텍스트'와 같은 형식으로 변하고 아래에 우리가 입력했던 텍스트가 나타나는 것을 볼 수 있다.  
- 'Control+C'로 종료 후 다음으로 넘어가보자.
***
- 나는 텍스트 박스와 전송 버튼이 필요하지 않으므로, 위의 코드에서 필요없는 부분을 삭제해, 아래와 같은 echo.py를 작성해 보았다.  
```python3
from flask import Flask, request
app = Flask(__name__)

@app.route("/")
def echo():
    return "I got input: " + request.args.get('input')

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000, debug=True)
```  
위의 코드는 따로 텍스트 박스와 전송 버튼이 없다.  
주소 창에 'ip주소:port번호/?input=입력_텍스트'와 같이 입력하면 화면에 'I got input: 입력_텍스트'가 나타난다.  
***
- 이제 Apache를 설치하고 Flask를 연동시켜보자.  
- ```sudo yum install httpd```로 Apache 설치
- ```sudo yum install python3-devel```
- ```sudo yum install gcc gcc-c++ make -y```
- ```sudo yum install httpd-devel```
- ```pip3 install mod_wsgi```
***
- 이제, 위에서 간략하게 만든 echo.py(원하는 이름으로) 코드를 이용해보자.  
위에서 작성한 echo.py의 코드는 아래와 같다.  
```python3
from flask import Flask, request

app=Flask(__name__)
@app.route('/')

def echo():
 return 'I got input: ' + request.args.get('input')

if __name__=='__main__':
 app.run(host='0.0.0.0', port=5000, debug=True)
```
- 그리고 flask_api.wsgi(원하는 이름으로, 확장자만 wsgi이면됨) 코드를 아래와 같이 작성해보자.  
```python3
activate_this = '/home/ec2-user/flaskproject/venv/bin/activate_this.py'
with open(activate_this) as f:
    exec(f.read(), dict(__file__=activate_this))

import sys
import logging

logging.basicConfig(stream=sys.stderr)
sys.path.insert(0, "/var/www/html/flaskproject/")

from echo import app as application
```
위의 코드에서 activate_this.py의 경로를 모르겠다면, 아까 생성한 가상환경안의 bin 폴더 안에 activate_this.py가 있는 경로로 들어가서 ```pwd```를 입력했을 때 output으로 나온다.  
sys.path.insert(0, "/var/www/html/flaskproject/")에서 경로는  '/var/www/html/프로젝트_폴더_이름'으로 나는 이전에 '프로젝트_폴더_이름'을 'flaskproject'으로 만들었기 때문. 각자 생성한 '프로젝트_폴더_이름'을 사용하면 된다.  
그리고 가장 중요한 부분은 가장 마지막 줄의 'from echo import app as application'이다. 여기서 echo는 아까 작성한 echo.py를 나타내는 것으로, 반드시 이름을 각자가 이전에 작성한 작성한 파일의 이름과 일치시켜야 한다.  
***
- 이제, httpd.conf 파일을 수정해보자
- 먼저, ```mod_wsgi-express module-config```명령어를 입력하고 output으로 나온 'LoadModule wsgi_module "---경로---"' 와 'WSGIPythonHome "---경로---"'의 두 줄을 복사해두자.
- 그리고 ```sudo vi /etc/httpd/conf/httpd.conf```명령어로 httpd.conf파일의 내용을 수정해보자.
- httpd.conf 파일의 가장 아래쪽에 방금 복사해 두었던 두 줄을 붙여넣고, 그 아래에 'WSGISocketPrefix run/wsgi'도 추가하자.
- 그리고 그 아래에  
```
Listen 5000
<VirtualHost *:5000>
    WSGIDaemonProcess flaskproject threads=5
    WSGIScriptAlias / /var/www/html/flaskproject/flask_api.wsgi

    <Directory /var/www/html/flaskproject>
        WSGIProcessGroup flaskproject
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```  
를 추가로 적어주자.  
위의 코드에서 두 개의 5000은 사용할 포트 번호를 말하는 것.  
flaskproject는 '프로젝트_폴더_이름'을 말하는 것.  
flask_api.wsgi는 아까 생성한 wsgi파일을 말하는 것.  
저장하고 빠져나가기 전에 'esc'를 누르고 '/LogLevel'라고 적고 엔터를 눌러 해당 위치를 찾아보자.  
'LogLevel warn' 이라고 되어 있는 것을 'LogLevel debug'로 변경하면 이후에 ```sudo tail -f /etc/httpd/logs/error_log```를 이용하여 디버깅할 때 좀 더 편리하다. 이 과정(LogLevel을 debug로 변경하는 과정)은 필요하다면 하고, 필요없으면 하지 않아도 문제 없음.  
- 이제 저장하고 편집화면을 빠져나가자.   
***
- ```sudo ln -sT ~/프로젝트_폴더_이름 /var/www/html/프로젝트_폴더_이름```명령어로 symlink를 생성
- ```sudo apachectl restart```명령어로 아파치 서버 재시작
- 만약 재시작이 되지 않는다면 ```sudo vi /etc/httpd/conf/httpd.conf```통해 수정한 부분이 잘 작성되었는지, 오탈자가 없는지, 다시 한번 확인하자.
***
- 이제, ec2인스턴스의_ip주소:5000/?input='hello everyone!!!' 를 주소창에 입력했을 때, 화면에 'I got input: hello everyone!!'이 보여야 한다.  
***
- 만약 보이지 않을 경우, ```sudo apachectl stop```으로 우선 아파치 서버를 중지시키고, echo.py를 작성한 위치로 이동해서 ```python echo.py runserver -d```명령어를 실행하고 다시 한번 주소창에 ec2인스턴스의_ip주소:5000/?input='hello everyone!!!' 를 입력해보자.  
- 이때, 잘 동작하지 않는다면 echo.py의 코드를 잘못 작성한 것. 코드에 오탈자가 있는지 다시 한번 확인, 에러 메시지 확인 하자.  
- 그리고 위의 경우에 잘 동작한다면, flask_api.wsgi의 코드가 잘못 작성된 것. 코드에 오탈자가 있는지, 경로를 제대로 작성했는지, 특히 가장 마지막 줄의 ```from echo import app as application```에서 'echo'가 각자가 작성한 코드 파일(나는 echo.py로 작성했기 때문에 echo)의 이름과 일치하는지를 다시한번 확인하자. 이때, 아까 언급한 ```sudo tail -f /etc/httpd/logs/error_log```명령어를 이용하면 좀 더 편하게 에러를 찾을 수 있다.  
- 모든 수정 후에는 ```sudo apachectl restart```로 아파치 서버를 재 시작 해주자.
