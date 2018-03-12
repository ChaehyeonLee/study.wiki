# HTML
> **HTML(HyperText Markup Language)** 은 Web page를 만드는 코드. <br>
이때, Web은 **public domain**(마치 바다처럼 특정 기업이 독점하지 않는다). <br>
HTML은 쉽지만 매우 중요하다. <br>
최신 버전에서 150+개의 TAG들이 존재하지만, 평균적으로 web page들은 약 25개 정도의 **TAG**들을 사용한다. <br>

## 1. HTML의 TAG들
```html
<strong>강조하기</strong>
<u>언더라인_밑줄</u>
<h1>제일_큰_글씨_제목</h1>
<h6>제일_작은_글씨_제목</h2>
<br> : 줄 바꿈, 닫는 태그는 없음
<p>단락(paragraph)태그</p>
<img> : 이미지
<ul><li>리스트의 항목</li>'''</ul>
<ol><li>리스트의 항목</li>'''</ol> : 리스트의 항목들 앞에 숫자를 numbering
<table><tr><td>테이블의 항목</td></tr></table> : 표
```
이미지 태그인 < img >는 이름 만으로는 정보가 부족하다. 이때 필요한 것이 속성(Attribute).<br>
예를 들어, <br>
< img src="coding.jpg" width="100%" > <br>
에서는 src와 width가 img 태그의 속성이다. <br>
<br>
부모 태그&자식 태그: 부모 태그는 포함하는 태그를 의미하고, 자식 태그는 포함되는 태그를 의미한다. <br>
예를 들어 목차, 목록, <u>li</u>st를 의미하는 < li >< /li > 태그는 아래와 같이 사용했을 때,
```html
<li>항목A_1</li>
<li>항목A_2</li>
<li>항목A_3</li>

<li>항목B_1</li>
<li>항목B_2</li>
<li>항목B_3</li>
```
어디서부터 어디까지가 서로 연관된 항목인지를 알 수 없기때문에, '항목A_1' 부터 '항목B_3'까지를 모두 같은 그룹으로 생각하게 된다. 이때, < li >태그의 부모 태그로 < ul >< /ul >태그를 사용한다.(Grouping). 만약 리스트를 나열할 때, 자동으로 숫자를 numbering하고 싶으면 < ul >태그 대신에 < ol > 태그를 사용하면 된다.(ul: unordered list, ol: ordered list). <br>

<br>
표를 나타내는 < table >태그는 아래와 같이 3가지 태그가 같이 사용됨

```html
<table>
  <tr>
     <td>내용1</td>
     <td>내용2</td>
         '''
  </tr>
  <tr>
    '''
  </tr>
  '''
</table>
```


## 2. TAG가 담는 '정보'
단락을 표현할 때는 <br>을 써서 줄 바꿈을 하는 것보다 <p></p>를 사용하는것이 좋음 <- 정보론적으로 좀 더 가치있기 때문 <br>
<p></p>태그는 정해진 여백(css를 이용)만큼 단락 사이가 벌어지기 때문에 시각적 자유도는 떨어짐 <br>
그러나 '정보'를 탄탄히 하는 훨씬 중요한 issue <br>

![img1](https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/HTML%26Internet_img1.PNG)

비슷한 예로, 시각적 아름다움을 위해 문자까지 통으로 이미지로 만들어버리면 **web의 accessibility**(예: 시각장애인의 경우 글자를 읽어주는 기능을 이용할 수 없음)의 측면에서도,**검색엔진**의 입장에서도 존재하지 않는 정보가 된다.

## 3. 사용 빈도수가 가장 높은 TAG 5개
1. < head >: 본문을 설명
2. < body >: 본문
3. < html >: head와 body를 감싸는 최고위층 태그
4. < title >
5. < meta >

html의 모든 태그들은 < head > 또는 < body > 둘 중 하나의 태그 아래에 놓이게 된다. <br>

![img3](https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/HTML%26Internet_img3.PNG)

< html > 위에는 항상 관용적으로 < !doctype html >을 써서 이 문서는 html이다 라는 것을 표현한다.<br>
<br>

< title > 태그는 아래와 같이 사용된다. <br>
< title > 제목1 < /title > 

![img2](https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/HTML%26Internet_img2.PNG)

검색엔진은 이 title을 책 표지와 같은 정보로서 사용한다. <br>
<br>

HTML을 UTF-8 형식으로 작성했을 때, 웹 브라우저도 UTF-8로 페이지를 열어야 한글이 이상하게 표현되는 상황이 발생하지 않는다. 이때, 웹 브라우저에게 "UTF-8"로 문서를 열어라! 라고 이야기 해줄 때 사용하는 태그는 < meta > 태그. 예를 들어 아래와 같이 사용한다. <br>
< meta charset="utf-8" > <br>


## 4. < a > 태그
anchor(닻)의 첫 글자를 딴 < a > 태그는, 검색엔진들이 전 세계의 웹을 항해하면서 웹페이지를 발견할 수 있게 했고, < a > 태그가 없었다면 모든 웹페이지들은 고립되었을 것. "정보의 바다에 정박한다." <br>
< a > 태그의 기능은 '링크 기능' <br>
< a > 태그는 아래와 같이 사용 가능
```html
< a href="https:// ~ " target="_blank" title="html5 specification">링크될 텍스트</a>
```   
위의 예에서, href는 h:hypertext, ref: reference 로 링크될 주소를 가르키고, target="_blank"는 링크를 새 tap에서 열고 싶을 때, title은 링크를 누르기 전에 마우스를 올려 놓으면 툴 팁으로 이 링크가 어떤 링크인지 알려주고 싶을 때 사용된다. <br>


# Internet
Internet을 도시에 비유하면 WEB은 건물하나, Internet을 도로에 비유하면 WEB은 자동차 한 대.

![img4](https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/HTML%26Internet_img4.PNG)

핵 공격에도 견뎌낼 수 있도록 분산된 통신 시스템의 필요성이 생김(처음에는 중앙 집중형) -> 인터넷 <br>

( info.cern.ch -> home of the first website ) <br>

인터넷은 최소한 두 대의 컴퓨터가 필요하다. 하나는 client로 동작하고, 하나는 server로 동작하게 될 것. web의 경우에 client는 web browser가 되고 server는 web server가 된다. 기본적으로, 웹 브라우저는 웹 서버에 request를 보내고 이 요청에 따라 웹 서버가 웹 브라우저에게 response를 보내주는 방식이다. <br>

(http는 Hyper Text Transfer Protocol을 나타내며 웹 브라우저와 웹 서버가 서로 통신할 때 사용된다.)

# 참고
웹페이지를 만들 때, <br>
댓글 기능은, "DISQUES" 또는 "LiveRe"라는 서비스를 이용하면 쉽게 할 수 있다. <br>
방문자와의 채팅 기능은, "tawk"라는 서비스를 이용하면 쉽게 할 수 있다. <br>
웹사이트 방문자 분석기는 "Google Analytics"서비스를 이용해 쉽게 할 수 있다.
 

