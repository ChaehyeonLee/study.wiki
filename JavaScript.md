## Basics

> 웹페이지도 **동적**으로 사용자와 **상호작용**할 수 있으면 좋겠다 -> JavaScript <br>
JavaScript는 기본적으로 HTML 위에서 동작하는 코드로 < script > JavaScirpt Code < /script > 와 같이 script 태그로 감싼다. <br>
사용자와 동적으로 상호작용하기 위해서 '이벤트'라는 개념이 존재하는데, 마우스를 클릭하거나, 마우스를 올려놓거나, 키보드를 누르는 등의 의미있는 사용자의 동작을 미리 정의해 둔 것. ex) onclick, onchange, onkeydown, ... <br>
예를 들어, 아래와 같이 사용가능함
```html
<input type="button" value="hi" onclick="alert('hi!')">
```
> 위의 onclick의 속성으로는 반드시 JavaScript가 와야한다. <br>

> JavaScript를 실행시키기 위해 반드시 HTML파일을 만들어야하는 것은 아니다. 콘솔을 이용해 간단하게 실행 시킬 수 있음. <br>
예) Console 창에서 alert('아무 문자...'.length)를 하게 되면 글자수를 알 수 있다. <br>
    이때, 입력하는 JavaScirpt Code는 현재 보고 있는 웹페이지를 대상으로 실행된다.

> < div >...</ div> 태그는 어떠한 기능도 의미도 없다. CSS를 쓰고 싶을 때 감싸주는 역할. 그러나 줄 바꿈이 된다. <br>
< div >와 같지만 줄 바꿈이 되지 않는 태그는 < span >...< /span > 태그 이다. <br>

## 선택자

