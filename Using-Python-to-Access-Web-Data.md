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

