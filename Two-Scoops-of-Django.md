- [ not clear ]
  - p. xxi : 비공개 소스 기반의 소프트웨어 스택
  - p. xxii : 데비안 리눅스, HP 아이팩(iPaq), 조프(Zope)
  - p. xxvi : PEP8 관례
  - p. xxviii : ORM, 비관계형 데이터베이스
## 들어가는 글
- 핵심 개념  
  - 단순 명료하게 하라(Keep It Simple, Stupid; KISS): "단순함은 곧 고도의 정교함이다"
  - 모델은 크게, 유틸리티는 모듈로, 뷰는 가볍게, 템플릿은 단순하게(Fat Models, Utility Modules, Thin Views, Stupid Template)
  - 시작은 장고 기본 환경으로부터: 코어 장고 컴포넌트 대신 다른 대안 템플릿이나 다른 종류의 ORM 또는 비관계형 데이터베이스를 도입하기 전에 장고 기본 환경에서 먼저 시스템을 구현해본다. 이렇게 기본 환경만으로 구현했을 때 생기는 문제를 우선적으로 해결하고 난 후 코어 장고 컴포넌트들을 다른 것들로 교체
  - 장고의 디자인 철학을 이해하도록 한다: 다른 프레임워크처럼 장고는 단지 뷰를 제공하는 도구 이상의 것이며 합리적으로 시간 내에 프로젝트들을 합치고 관리하는 데 큰 도움이 되는 디자인의 한 방법, https://docs.djangoproject.com/en/1.8/misc/design-philosophies
  - 12 팩터 앱(Twelve-Factor App): 웹 기반 애플리케이션 디자인의 통합 전략인 12팩터 앱 방법론은 많은 숙련된 장고 개발자와 코어 장고 개발자들 사이에서 최근 인기를 끌고 있는 주제. 확장 가능하고 배포 가능한 앱을 만드는 방법론. http://12factor.net 또는 http://12factor.net/ko/

## 1장. 코딩스타일
#### 1.2 PEP 8
PEP 8은 파이썬 공식 스타일 가이드이다. http://www.python.org/dev/peps/pep-0008  
PEP 8에서는 다음과 같은 코딩 관례들을 다루고 있다.
 - 들여쓰기에는 스페이스를 네 칸 이용한다
 - 최상위 함수와 클래스 선언 사이를 구분 짓기 위해 두 줄을 띄운다
 - 클래스 안에서 메서드들을 나누기 위해 한 줄을 띄운다
이미 PEP 8이 아닌 다른 관례를 따르고 있는 기존 장고 프로젝트에 참여중이라면 그냥 기존 관례를 따르도록 하고, 기존 관례를 따를지 기존 관례를 깰지에 대한 고민에 관해서는 PEP8의 "A Foolish Consistency is the Hobgoblin of Little Minds"를 참고. http://wscoops.co/hobgoblin-of-little-minds