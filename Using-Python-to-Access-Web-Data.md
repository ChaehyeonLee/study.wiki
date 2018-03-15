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
ASCII: American Standard Code for Information Interchange <br>
ord()함수를 쓰면 아스키 코드 몇 번인지 알 수 있다. 예) ord('e')라고 사용하면 101를 리턴 <br>
아스키코드는 각 문자를 7비트로 표현하므로 총 128개의 문자를 표현할 수 있다. <br>
<br>
유니코드(uni code)는 각 나라별 언어를 모두 표현하기 위해 나온 코드 체계로 멀티 바이트로 되어 있다. <br>
기존의 7비트 또는 8비트 시스템과 멀티 바이트로 된 유니코드간의 호환성 및 변환을 위해 만들어진 가변 길이 문자 인코딩 방식으로 UTF-16(2 bytes, fixed length), UTF-32(4 bytes, fixed length), UTF-8(1-4 btes, variable length)이 있고, 이 중에서 UTF-8이 시스템간의 데이터 이동에 있어서는 best practice이다. <br>
UTF-8은 ASCII를 overlap하기 때문에, string 을 읽다가 아스키 코드에 포함되지 않는 문자를 만나게 되면 자동적으로 utf-8으로 인코딩되어있는 것을 알 수 있다. <br>
<br>
python2에서 regular string과 unicode string은 서로 다르지만, python3에서는 모든 string은 내부적으로 unicode로 되어있다. <br>
또한, python2에서 byte string과 regular string은 같고 unicode string은 이와 다르지만, python3에서는 regular string과 unicode string은 같지만 byte string은 이와 다르다. <br>
<br>
우리가 네트워크 소켓을 이용하여 데이터를 주고 받을 때는 bytes로 주고 받지만, python의 내부에서 string은 unicode로 되어있다. 따라서 통신을 할 때는 이 둘 간에 encoding과 decoding을 해주어야 한다. 소켓을 통해 데이터를 받는 아래 코드를 보면, <br>
```python
while True:
    data = mysock.recv(512)
    if ( len(data) < 1 ) :
        break
    mystring = data.decode()
    print(mystring)
```
data는 socket을 통해 받은 bytes이고, mystring은 이를 decode한 unicode임을 생각할 수 있다. <br>
반대로 socket을 통해 데이터를 보낼 때는 encoding을 해 주면 unicode가 bytes로 바뀌어 전송된다 <br>

## 2. Retrieving Web Pages
python에서는 socket work를 위한 library가 있다.
```python
import urllib.request, urllib.parse, urllib.error

fhand = urllib.request.urlopen('http://data.pr4e.org/romeo.txt')
for line in fhand:
    print(line.decode().strip())
```

## 3. Parsing Web Pages
Search engine이 웹 페이지를 scrape하는 것을 "spidering the web" 또는 "web crawling"이라고 부른다.<br>
<br>

# Web Services and XML
## 1. Data on Web
Wire Protocol: Sending Data Across the "Net", What we send on the "wire" <br>
ex) Python Dictionary -> Serialize -> "Wire Format(Serialization Format, 예를 들어 XML, JSON)" -> De-Serialize -> Java HashMap <br>
<br>
## 2. eXtensible Markup Language(XML)
XML의 주목적은 share structured data. XML과 HTML은 SGML(Standard Generalized Markup Language)의 간소화된 subset에서 시작됨<br>
```html
XML Basics
- Start Tag
- End Tag
- Text Content
- Attribute
- Self Closing Tag  => 예를 들어, <email hide="yes" />
```
## 3. XML Schema
To establish a contract as to what is valid XML <br>
XML의 Validation을 확인하기 위해 XML Document와 XML Schema Contract를 비교한다. <br>
World Wide Web Consortium(W3C)에서 만든 XML Schema의 이름은 XSD이다. <br>
```html
XSD Structure
- xs: element
- xs: sequence
- xs: complexType

XSD Constraints
  예를 들어
- minOccurs="0"
- maxOccurs="10"
이면 해당 태그가 최소 0번, 최대 10번 포함되어있음을 의미한다.

XSD Data Types
- xs:string
- xs:date
- xs:dateTime  => dateTime format의 예로는 2002-05-30T09:30:10Z
- xs:decimal
- xs:integer
```
<br>

## 4. Parsing XML
```python
import xml.etree.ElementTree as ET
data = '''<person>
  <name>Chuck</name>
  <phone type="intl">
     +1 734 303 4456
   </phone>
   <email hide="yes"/>
</person>'''

tree = ET.fromstring(data)
print('Name:',tree.find('name').text) #Name: Chuck가 프린트됨
print('Attr:',tree.find('email').get('hide')) #Attr: yes가 프린트 됨
```
위의 코드를 보면, 우선 data = ''' ~ ''' 은 potentially multi-line string을 의미한다. <br>
ET.fromstring(data) 함수는 인자로 들어온 XML data를 가지고 tree를 만들어서 반환한다. 그러나 만약 data에 syntax error가 있으면 실패한다.<br>
<br>
```python
import xml.etree.ElementTree as ET
input = '''<stuff>
    <users>
        <user x="2">
            <id>001</id>
            <name>Chuck</name>
        </user>
        <user x="7">
            <id>009</id>
            <name>Brent</name>
        </user>
    </users>
</stuff>'''

stuff = ET.fromstring(input)
lst = stuff.findall('users/user')
print('User count:', len(lst))
for item in lst:
    print('Name', item.find('name').text)
    print('Id', item.find('id').text)
    print('Attribute', item.get("x"))
```
위의 코드에서 stuff.findall('users/user')는 users태그밑의 user태그들을 모두 찾아 리스트로 반환한다. 이때 user태그들 또한 모두 tree구조로 되어있다.(즉, list of trees가 반환됨)<br>
<br>

# JSON and the REST Architecture
## 1. JavaScript Object Notation(JSON)
JSON represents data as nested 'lists' and 'dictionaries'
```python
import json
data = '''{
  "name" : "Chuck",
  "phone" : {
    "type" : "intl",
    "number" : "+1 734 303 4456"
   },
   "email" : {
     "hide" : "yes"
   }
}'''

info = json.loads(data) # dictionary가 반환됨
print('Name:',info["name"])
print('Hide:',info["email"]["hide"])
```
JSON은 XML만큼 rich하진 않지만 그 simplicity덕분에 사용하기에는 훨씬 쉽다.<br>
```python
import json
input = '''[
  { "id" : "001",
    "x" : "2",
    "name" : "Chuck"
  } ,
  { "id" : "009",
    "x" : "7",
    "name" : "Chuck"
  }
]'''

info = json.loads(input) #list가 반환됨
print('User count:', len(info))
for item in info:
    print('Name', item['name'])
    print('Id', item['id'])
    print('Attribute', item['x'])
```
<br>

## 2. Service Oriented Approach
소프트웨어 시스템들, 어플리케이션들을 서로 연결하는 service-oriented approach는 organization들이 data를 공유하는 방법에 있어서 변화를 일으켰다. 이 접근법은 시스템 사이에 service layer를 추가하면서 기존의 data sharing 방법을 향상시켰다. 서로 다른 어플리케이션 사이에서의 data sharing은 그 format이 맞지 않을 수 있고, 따라서 이를 수정하고 변형시켜서 data를 받는 과정이 필요하다. 이는 시간이 걸리고 bottlenecks 과 overload로 이어질 수 있다. 따라서 Service Oriented Approach는 어플리케이션 사이에 service layer를 추가시키고, 이 service layer가 data를 common format으로 변형시켜 다른 어떤 곳에서든지 사용할 수 있게 한다. <br>
New applications can be added to grow overall system architectures in the same way. The data in each application, is offered up as a service which any other application can consume. <br>
<br>

