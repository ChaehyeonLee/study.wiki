1. AWS 계정 생성 후, Amazon Linux(프리티어 t2.micro)새로운 인스턴스 생성
2. ```chmod 400 pem파일``` 명령으로 접근 권한 수정
3. ```ssh -i pem파일 ec2-user@ip주소``` 로 접속
4. 처음 접속시 ```sudo yum update```명령어로 기설치된 서비스 업데이트
5. ```sudo yum install python36```으로 python 3.6 버전 설치(sudo yum install python3 명령어는 동작하지 않음)
6. ```python3 -m venv 가상환경이름```명령어로 가상환경 생성
7. ```. 가상환경이름/bin/activate```명령어로 가상환경에 들어감(가상환경에 들어가면 셸 프롬프트 앞에 (가상환경이름)이라고 출력됨
8. 가상환경 안에서 ```python -V```를 입력하면 python3 버전이 출력되는것을 확인할 수 있다.(```deactivate```명령어로 가상 환경에서 벗어날 수 있음)
9. ```pip install Flask```명령어로 Flask 설치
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
11. 해당 인스턴스의 5000번 포트로 접속하면, 위의 코드에 의해 'Hello SKT'라는 문장이 출력됨 