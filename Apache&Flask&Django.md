> mod_wsgi를 이용해 5000번 포트로 request가 들어오면 flask api 서버로, 8080번 포트로 request가 들어오면 django api 서버로 보내도록 구축해보자.(우선, api 서버들은 각각 echoing만 하도록 간단히 만들어봄)
- AWS 계정 생성 후, Amazon Linux(amazon linux2 ami(hvm), ssd volume type, 프리티어 t2.micro) 새로운 인스턴스 생성
- 인스턴스를 생성시 .pem 파일이 없다면 새로 만들기
- ```chmod 400 pem파일_이름.pem``` 명령으로 접근 권한 수정
- ```ssh -i pem파일_이름.pem ec2-user@인스턴스의_ip주소``` 로 접속
- 처음 접속시 ```sudo yum update```
- ```chmod 711 /home/ec2-user``` 명령으로 해당 계정의 디렉토리에 일반 사용자 실행권한을 줌
- ```sudo yum install python3-pip```으로 pip3 설치
- ```sudo pip3 install virtualenv```명령어로 가상 환경 생성을 위한 virtualenv설치
- ```sudo yum install tree``` 디렉터리 구조를 한눈에 보기 쉽도록 tree 설치
- ```mkdir SKT``` 프로젝트 폴더(SKT는 임으로 정한 이름, 다른 이름을 사용해도 전혀 상관 없음) 생성
- ```cd SKT`` 프로젝트 폴더로 이동
- ```sudo yum install httpd```로 Apache 설치
- ```sudo yum install python3-devel```
- ```sudo yum install gcc gcc-c++ make -y```
- ```sudo yum install httpd-devel```
- ```sudo pip3 install mod_wsgi```

***

- ```virtualenv venv_flask_API```로 flask API 서버를 위한 가상 환경 생성(venv_flask_API는 임의로 붙인 이름, 다른 이름을 사용해도 됨)
- ```. venv_flask_API/bin/activate``` 방금 생성한 가상 환경 실행(가상 환경 종료는 ```deactivate```)
- ```python -V```를 하면, python3임을 확인 가능
- ```which python```으로 python 명령어의 경로를 확인하면 가상환경 내의 bin 디렉터리 내부의 python 명령어를 나타내고 있다는 것을 알 수 있음
- ```pip3 install Flask``` Flask 설치
- ```mkdir flask_API``` flask api를 위한 코드 작성을 위해 폴더 생성(flask_API는 임의로 붙인 이름으로, 다른 이름을 사용해도 전혀 상관 없음)
- ```cd flask_API```으로 해당 폴더로 이동

***

- 이제 flask를 이용해 간단히 echoing하는 코드 작성 해보자. 
- ```vi echo.py```로 편집기를 실행시키자. (echo.py의 echo는 다른 이름을 사용하여도 전혀 상관 없음)  
```python3
from flask import Flask, request
app = Flask(__name__)

@app.route("/")
def echo():
    input_text = request.args.get('input')
    if input_text:
        return "Flask got input: " + input_text
    else:
        return '<form method="GET"><input name="input"><input type="submit" value="Send Text"></form>'
if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000, debug=True)
```
주소창에 "인스턴스_ip주소:5000/?input='아무거나_텍스트'" 형식으로 요청이 들어올 경우에는 "Flask got input: 아무거나_텍스트"라고 화면에 보여주고, "인스턴스_ip주소:5000/"의 형식으로 요청이 들얼 경우에는 텍스트를 입력할 수 있는 텍스트 박스와 전송 버튼이 화면에 표시되어 input 값을 받고 넘어갈 수 있도록 하였음.  

***

- 이제 wsgi를 위한 flask_api.wsgi를 작성해보자.(flask_api.wsgi는 다른 이름을 사용해도 상관없음. 확장자만 wsgi이면 된다)
- 우선, 이전에 생성한 가상 환경 폴더(venv_flask_API)로 이동한 후, 그 안의 bin 폴더로 이동하자. 'activate_this.py'라는 파일을 눈으로 확인 한 후, ```pwd```명령어로 해당 경로를 복사해두자.
- 다시, 아까 작성한 echo.py가 있는 flask_API 폴더로 이동해서 ```vi flask_api.wsgi```명령어로 wsgi 코드를 작성해보자.  
```python3
activate_this = '/home/ec2-user/SKT/venv_flask_API/bin/activate_this.py'
with open(activate_this) as f:
    exec(f.read(), dict(__file__=activate_this))

import sys
import logging

logging.basicConfig(stream=sys.stderr)
sys.path.insert(0, "/var/www/html/SKT/flask_API")

from echo import app as application
```
위의 코드에서 activate_this = '----activate_this.py_가_있는_경로----' 부분에, 방금 pwd로 확인 후 복사해두 었던 activate_this.py가 있는 경로를 넣어주면 된다.  
'sys.path.insert(0, "/var/www/html/SKT/flask_API")'에도 각자 생성한 폴더의 이름과 맞춰서 경로를 적어주자.  
여기서 가장 중요한 부분은 가장 마지막 줄의 'from echo import app as application' 부분이다. 여기서 'echo'는 좀 전에 작성한 echo.py를 나타내는 것으로, 각자가 작성한 파일의 이름과 반드시 일치시켜줘야 한다.  

***
- 이제, httpd.conf 파일을 수정해보자
- 먼저, mod_wsgi-express module-config명령어를 입력하고 output으로 나온 'LoadModule wsgi_module "---경로---"' 와 'WSGIPythonHome "---경로---"'의 두 줄을 복사해두자.
- 그리고 sudo vi /etc/httpd/conf/httpd.conf명령어로 httpd.conf파일의 내용을 수정해보자.
- 우선, 'IncludeOptional conf.d/*.conf'이 적혀있는지 확인하자(기본적으로 가장 마지막 줄에 위치해 있음). 이는 이후에 '/etc/httpd/conf.d' 폴더 아래에 작성할 '.conf' 파일들을 포함시키기 위한 것.
- httpd.conf 파일의 가장 아래쪽에 방금 복사해 두었던 두 줄을 붙여넣고, 그 아래에 'WSGISocketPrefix run/wsgi'도 추가하자.
- 저장하고 빠져나가기 전에 'esc'를 누르고 '/LogLevel'라고 적고 엔터를 눌러 해당 위치를 찾아보자.
'LogLevel warn' 이라고 되어 있는 것을 'LogLevel debug'로 변경하면 이후에 sudo tail -f /etc/httpd/logs/error_log를 이용하여 디버깅할 때 좀 더 편리하다. 이 과정(LogLevel을 debug로 변경하는 과정)은 필요하다면 하고, 필요없으면 하지 않아도 문제 없음.
- 이제 저장하고 편집화면을 빠져나가자.
- 그리고 ```cd /etc/httpd/conf.d```로 이동하자.
- ```sudo vi flask_API.conf```로 편집기를 실행시킨 후
- 
```
Listen 5000
<VirtualHost *:5000>
    WSGIDaemonProcess SKT/flask_API threads=5
    WSGIScriptAlias / /var/www/html/SKT/flask_API/flask_api.wsgi

    <Directory /var/www/html/SKT/flask_API>
        WSGIProcessGroup SKT/flask_API
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```
포트는 각자 사용할 번호로 수정하면 됨(나는 5000번 포트를 사용했기 때문에 'Listen 5000'과 'VirtualHost *:5000'이라고 작성함 )  
WSGIDaemonProcess, WSGIScriptAlias, <Directory, WSGIProcessGroup 뒤의 내용은 각자의 폴더 이름과 경로에 맞추어 수정해주면 된다.(잘 모르겠으면, 위의 내용들을 읽어보면 자신이 작성한 이름과 비교해보면서 찾을 수 있음)  
- 이제 저장을 한 후, 편집기를 나가자

***

- ```sudo ln -sT ~/SKT /var/www/html/SKT```명령어로 symlink를 생성  
- AWS의 EC2 Management Console에서 해당 인스턴스의 인바운드 규칙 편집을 통해 5000번 포트를 열어주자(각자 echo.py와 flask_API.conf에서 사용한 포트 번호에 맞춰서)
- ```sudo apachectl restart```명령어로 아파치 서버 재시작
- 만약 재시작이 되지 않는다면 ```sudo vi /etc/httpd/conf/httpd.conf```통해 수정한 부분이 잘 작성되었는지, 오탈자가 없는지, 다시 한번 확인하자.
- 이제, ec2인스턴스의_ip주소:5000/?input='hello everyone!!!' 를 주소창에 입력했을 때, 화면에 'Flask got input: hello everyone!!'이 보여야 한다.
- 또, ec2인스턴스의_ip주소:5000/ 로 접속했을 때, 텍스트 박스와 전송 버튼이 보이고, 내용을 입력해서 버튼을 눌렀을 때 해당 내용이 화면에 나타나야 한다.

***
- 만약 보이지 않을 경우, ```sudo apachectl stop```으로 우선 아파치 서버를 중지시키고, echo.py를 작성한 위치로 이동해서 ```python echo.py runserver -d```명령어를 실행하고 다시 한번 주소창에 ec2인스턴스의_ip주소:5000/?input='hello everyone!!!' 를 입력해보자.
- 이때, 잘 동작하지 않는다면 echo.py의 코드를 잘못 작성한 것. 코드에 오탈자가 있는지 다시 한번 확인, 에러 메시지 확인 하자.
- 그리고 위의 경우에 잘 동작한다면, flask_api.wsgi의 코드가 잘못 작성된 것. 코드에 오탈자가 있는지, 경로를 제대로 작성했는지, 특히 가장 마지막 줄의 'from echo import app as application'에서 'echo'가 각자가 작성한 코드 파일(나는 echo.py로 작성했기 때문에 echo)의 이름과 일치하는지를 다시한번 확인하자. 이때, 아까 언급한 ```sudo tail -f /etc/httpd/logs/error_log```명령어를 이용하면 좀 더 편하게 에러를 찾을 수 있다.
- 모든 수정 후에는 sudo apachectl restart로 아파치 서버를 재 시작 해주자.

***

- 이제, Django API 서버를 위와 같이 만들어보자.
- 우선, Flask를 위한 가상 환경을 꺼야한다. ```deactivate```
- SKT 폴더로 이동해보자.('venv_flask_API'가 위치한 곳)
- ```virtualenv venv_django_API```로 가상 환경을 생성
- ```. venv_django_API/bin/activate```로 가상 환경 실행
- ```sudo pip3 install django```
- ```python -m django --version```으로 장고 설치 확인 및 버전 확인  
- ```django-admin startproject django_API```으로 장고 프로젝트 생성(django_API는 각자 원하는 이름으로 생성해도 됨)

-----수정중---------
- ```django_API.conf```작성
- django settings.py 에서 allowed -> '*'
- 인바운드 규칙 편집
- python manage.py startapp echo
- settings.py -> installed app에 추가
- app폴더 안에서 urls.py 작성
- views.py 작성
- 최상위 urls.py에서 include 임포트하고
- path('', include('echo.urls')),추가
- manage.py와 같은 곳에 templates폴더 생성
- templates 안에 앱 이름과 같은 폴더 생성하고 그 아래에 html 생성
- settings.py 의 templates의 dir을 설정