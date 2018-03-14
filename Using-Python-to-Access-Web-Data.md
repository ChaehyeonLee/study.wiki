# Regular Expressions
Regular Expressions는 매치되는 strings를 parsing하는데에 유용하게 사용된다. <br>
Regular Expressions를 사용하기 전에 먼저 "import re" 를 통해 라이브러리를 임포트시켜줘야 한다. 
## 1. Regular Expressions
```html
^        그 줄의 시작 부분에 매칭
$        그 줄의 끝 부분에 매칭
.        어떤 문자가 오든지 상관 없음
\s       공백
\S       공백이 없는 문자
*        문자를 0번 또는 그 이상 반복
*?       문자를 0번 또는 그 이상 반복 (non-greedy)
+        문자를 1번 또는 그 이상 반복
+?       문자를 1번 또는 그 이상 반복 (non-greedy)
[aeiou]  괄호 안의 나열된 문자들 중에 하나의 문자와 매치
[^XYZ]   괄호 안의 나열되지 않은 문자들 중에 하나의 문자와 매치
[a-z0-9] The set of characters can include a range
(        어디서 string extraction이 시작될 것인지를 나타냄
)        어디서 string extraction이 끝날 것인지를 나타냄
```
예를 들어, ^X.*: 를 위를 바탕으로 해석해보면 <br>
```html
^X       line이 'X'문자로 시작하고
.        아무(any) 문자가
*        0번 또는 그 이상 반복되고
:        콜론(:)이 나오는
```
line을 찾아내게 된다. <br>
<br>
또, ^X-\S+: 를 해석해보면 <br>
```html
^X-      line이 'X-' 로 시작하고
\S       공백이 없는 문자가
+        한 번 또는 그 이상 반복되고
:        콜론(:)이 나오는 
```
line을 찾아내게 된다. <br>

## 2. Extracting Data
re.search() 함수는 그 string이 regular expression에 매치되는지 않는지에 대한 True/False를 반환한다. <br>
만약 매칭되는 strings가 추출되기를 원한다면, re.findall()함수를 사용해야 한다. 추출된 string은 list로 반환된다.<br>
<br>
대괄호([])안의 문자 또는 숫자는 하나의 digit을 의미한다. <br>
[0-9]+ 의 경우에는 +가 하나 또는 그 이상을 의미하므로 하나 또는 그 이상의 digit을 의미한다. <br>
<br>
문자의 반복을 의미하는 * 와 + 는 바깥 방향(outward)으로 뻗어나간다. <br>
이때, Greedy Matching의 개념을 생각할 수 있는데, <br>
^F.+:의 경우를 생각해보자
```html
^F        'F' 문자로 시작하고
.+        하나 이상의 아무(any) 문자가 나오고
:         콜론(:)으로 끝나는
```
line을 찾아내는 표현식이다. 이때, 만약 여러 line 중에 'From: Using the: character'이라는 line이 있다고 생각해보자<br>
이 경우에는 과연, 'From:'을 가져와야 할까 아니면 'From: Using the:'를 가져와야할까? <br>
Greedy Matching을 사용하게 되면, 최대한으로 크게 가져오게 되므로 'From: Using the:'를 가져오게 되고<br>
Non-Greedy Matching을 사용하게 되면, 매치되는 최소 크기로 가져오게 되므로 'From:'을 가져오게 된다.<br>
Greedy Matching을 사용하려면 * 또는 + 만 사용하면 되고, <br>
Non-Greedy Matching을 사용하려면 * 또는 + 뒤에 ?를 붙여서 사용하면 된다. <br>
<br>
또 다른 예를 생각해보자 <br>
From emailaddress@uct.ac.za Sat Jan 5 09:14:16 2018 <br>
의 경우 \S+@\S+를 사용하게 되면 Greedy Matching을 사용하므로 'emailaddress@uct.ac.za'를 가져오게 되지만, <br>
\S+?@\S+?와 같이 Non-Greedy Matching을 사용하게 되면 s@u만을 가져오게 된다. <br>
그러나 이 경우에서 \S+@\S+ 와 같이 email주소를 가져오는것은 좋은 방법이 아니다. <br>
따라서, 이를 좀 더 좋게 tuning해보면(fine-tuning), <br>
re.findall('^From (\S+@\S+)', x) 와 같이 <br>
findall을 통해 line을 찾을 때는 좀 더 자세하게 찾고 <br>
찾은 line에서 괄호(())를 통해 특정부분만 추출하는 것이 가능하다. <br>
<br>
이메일 주소에서 @의 뒷부분만 추출하고 싶을 때는 <br>
lin = 'From emailaddress@uct.ac.za Sat Jan 5 09:14:16 2018' <br>
findadll('^From .*@([^ ]*)', lin) <br>
와 같이 작성하면 된다. 이는 위를 참고했을 때, <br>
```html
^From      'From'으로 시작하고
           스페이스가 하나 있고
.*         아무(any) 문자나 0번 또는 그 이상 반복되고
@          '@'문자가 나오고
[^ ]*      공백이 아닌 문자가 0번 또는 그 이상 반복되는
```
line을 찾아서 '@'문자 뒤의 '공백이 아닌 문자가 0번 또는 그 이상 반복되는'부분 만을 추출하는 표현식이라는 것을 알 수 있다.<br>
<br>
Regular Expression에서 사용되는 character를 regular expression으로 사용하지 않고, 그 문자 그대로를 의미하게 사용하고 싶으면 ' \ '를 앞에 붙이면 된다. 예를 들어 ' $ '문자를 문자 그대로 달러를 의미하게 하고 싶으면 ' \\$ '라고 적으면 된다.<br>
# Networks and Sockets
## 1. Networked Technology
> “In computer networking, an Internet socket or network socket is an endpoint of a bidirectional inter-process communication flow across an Internet Protocol-based computer network, such as the Internet.”

Common TCP Ports
```html
Telnet(23) - Login
SSH(22) - Secure Login
HTTP(80)
HTTPS(443) - Secure
SMTP(25) - Mail
IMAP(143/220/993) - Mail Retreival
POP(109/110) - Mail Retrieval
DNS(53) - Domain Name
FTP(21) - File Transfer
```
python에서는 아래 3줄의 코드만 작성하면 socket을 이용해 Host에 connect할 수 있다.
```python
import socket
mysock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
mysock.connect( ('data.pr4e.org', 80) )
```

## 2. Hypertext Transfer Protocol(HTTP)
HTTP는 브라우저가 인터넷을 통해 서버로 부터 web documents를 retrieve하기 위한 set of rules 이다. <br>
python으로 socket을 통해 Host에 request를 보내고 response를 받는 코드는 아래와 같이 할 수 있다.
```python
import socket

mysock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
mysock.connect(('data.pr4e.org', 80))

#파이썬의 string은 unicode로 되어있기 때문에 utf-8으로 인코딩
cmd = 'GET http://data.pr4e.org/romeo.txt HTTP/1.0\r\n\r\n'.encode()
mysock.send(cmd)

while True:
    data = mysock.recv(512)
    if (len(data) < 1):
        break
    print(data.decode(),end='')
mysock.close()
```

# Programs that Surf the Web
## 1. Unicode Characters and Strings

