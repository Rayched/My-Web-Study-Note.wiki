<h3>Side Project - Web Page 만들기 작업 log</h3>

<p>
생활코딩의 HTML 강의를 보고, 영감을 받아서
<br/>
정적인 웹 페이지를 하나 만들어보기로 결정함.
</p>

<hr/>

<ul>
<li>Web의 기본 요소인 HTML과 CSS, Javascript에 대해 정리해놓은 웹 페이지</li>
<li>HTML로 웹 페이지의 기본 뼈대를 만들고, 추후 CSS로 홈페이지 꾸미기</li>
<li>Javascript 공부하면서 배운 것들 중 괜찮은 것은 적용해보자.</li>
</ul>
<hr/>
<br/>

<h4>2023.04.07 - 금요일 작업일지</h4>
<p>Github를 통해서 웹 호스팅 완료 <br/>
이제 하단의 url을 통해서 내가 만든 웹 페이지를 외부에서도 들어갈 수 있게됨.<br/>
(웹페이지 도메인은 아직 없기 때문에 해당 프로젝트의 Github repository의 Actions 참조할 것)
</p>
<hr/>
<h4>2023.04.08 - 토요일 작업일지</h4>
<p>HTML, CSS, Javascript 페이지 별 카테고리 세부화<br/>
Main Home으로 돌아가는 것은 상단의 'Web Page'를 클릭하면 
<br/>Main Home(index.html)로 돌아가기 때문에<br/>
별도로 링크를 추가하지는 않았음.
</p>
<hr/>

<h4>2023.04.12 - 수요일 작업일지</h4>
<p>
제목, 카테고리 부분에 CSS 스타일 시험 적용(CSS 배운거 실습하기)<br/>
CSS 스타일 적용에 문제없도록 하기위한 테스트
</p>
<hr/>

<h4>2023.04.13 - 목요일 작업일지</h4>
<p>
CSS 레이아웃 배치를 조금 더 수월하게 하기 위해서, 더 나아가<br/>
작성한 코드가 뭔가 지저분해보여서 통째로 Reform하였음.<br/>
기본 구조를 'title', 'body', 'buildlog' 세 가지 컨테이너로 나누고<br/>
여기서 body 안에 menu와 content를 집어넣었다. <br/>
(메뉴와 메인 콘텐츠를 표시하는 영역은 수평으로 배치하고 <br/>
바로 아래에 buildlog를 수직 배치를 하고 싶었기에 이런 식으로 코드 구조를 개편함.)<br/>
레이아웃을 내가 원하는 형태로 배치하기 위해서 방법을 찾아보다가 <br/>
css의 float 속성으로 레이아웃을 배치할 수 있다는 것을 알게됐고 <br/>
구글링을 해서 나온 강의를 참고해서 내 Web Page의 CSS Style에 반영해봤다. <br/>
<a href="https://ofcourse.kr/css-course/%EC%88%98%ED%8F%89-%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EA%B5%AC%EC%84%B1">▶ ofcourse - css 코스 - 수평 레이아웃 구성</a> <br/><br/>
추가적으로 HTML, CSS, Javascript 페이지로 넘어가는 HTML 파일을 일일히 수정하기 귀찮아서 <br/>
전부 다 삭제하고 다시 만들었다. (이거는 내 실수, 코드만 ctrl c+v하면 됐는데 말이다...) <br/>
대략적인 HTML 구조와 CSS 스타일을 완성하고 github에 project를 업데이트했다. </p>
<hr/>
<br/>
<h4>2023.04.16 - 일요일 작업일지</h4>
<p>
평일에 알바하면서 내가 만든 정적인 웹페이지를 보면서 생각난 것을 반영하였다.<br/>
만약 다른 사용자가 내가 만든 웹페이지에서 'HTML'에 관한 페이지를 보다가 <br/>
'CSS'나 'Javascript' 페이지로 넘어가려면 상단의 'Web Page'를 클릭해서 메인 홈으로 돌아와서<br/>
'CSS'나 'Javascript' 링크를 클릭해야 해당 내용의 페이지로 넘어가진다. <br/>
이러한 점이 편의성을 떨어트린다고 판단해서 현재 보고있는 페이지에서 다른 카테고리로 넘어갈 수 있게 <br/>
'메인 메뉴(HTML, CSS, Javascript)'와 '서브 메뉴(HTML - HTML의 정의, HTML 문서 구조 등 세분화된 카테고리)'로 <br/>
메뉴를 구분지었다. 그리고 추가적으로 내가 어떤 페이지를 보고있는 지를 알 수 있게끔 해놨다. <br/>
(예: HTML을 보고있다. => '1. HTML ◀'와 같은 형태로 현재 내가 보는 페이지를 쉽게 확인가능) <br/>
+ 상단 타이틀 바에 나오는 홈페이지 이름 변경함. (Web Page → Web Study Note)
</p>
