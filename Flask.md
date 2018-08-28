1. AWS 계정 생성 후, Amazon Linux(프리티어 t2.micro)새로운 인스턴스 생성  
2. ```chmod 400 pem파일``` 명령으로 접근 권한 수정
3. ```ssh -i pem파일 ec2-user@ip주소``` 로 접속
4. 처음 접속시 ```sudo yum update```명령어로 기설치된 서비스 업데이트
5. ```sudo yum install python36```으로 python 3.6 버전 설치(sudo yum install python3 명령어는 동작하지 않음)
6. ```python3 -m venv 가상환경이름```명령어로 가상환경 생성
7. ```. 가상환경이름/bin/activate```명령어로 가상환경에 들어감(가상환경에 들어가면 셸 프롬프트 앞에 (가상환경이름)이라고 출력됨
8. 가상환경 안에서 ```python -V```를 입력하면 python3 버전이 출력되는것을 확인할 수 있다.(```deactivate```명령어로 가상 환경에서 벗어날 수 있음)
9. ```pip install Flask```명령어로 Flask 설치  
***
10. run.py라는 이름의 파일을 생성해 코드를 작성  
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

11. 실행 후, 해당 인스턴스의 5000번 포트로 접속하면, 위의 코드에 의해 'Hello SKT'라는 문장이 출력됨  
***
12. 이제 간단한 echo server를 만들어보자.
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
위의 코드를 echo.py라는 파일에 저장했을때, ```python echo.py```로 실행시키고 해당 주소의 5000번 포트로 접속 했을 때,  
텍스트를 입력할 수 있는 박스 하나와 그 오른쪽의 전송을 위한 Send Text 버튼을 볼 수 있다.  
텍스트를 입력 후 Send Text 버튼을 누르면 주소창의 URL이 'ip주소:port번호/echo?text=작성한_텍스트'와 같은 형식으로 변하고 아래에 우리가 입력했던 텍스트가 나타나는 것을 볼 수 있다.  
***
13. 나는 텍스트 박스와 전송 버튼이 필요하지 않으므로, 위의 코드에서 필요없는 부분을 삭제해, 아래와 같은 echo2.py를 작성해 보았다.  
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