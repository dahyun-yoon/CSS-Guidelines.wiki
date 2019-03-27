
<ol>
<li><ac:link ac:anchor="GA/GTM 속성 적용" />GA/GTM 속성 적용</li>
<li><ac:link ac:anchor="맞춤측성 설정" />맞춤측성 설정</li>
<li><ac:link ac:anchor="이벤트 태깅작업시 유의사항"><ac:plain-text-link-body><![CDATA[이벤트 태깅작업시 유의사항 ]]></ac:plain-text-link-body></ac:link>이벤트 태깅작업시 유의사항</li>
<li><ac:link ac:anchor="전자상거래"><ac:plain-text-link-body><![CDATA[전자상거래 ]]></ac:plain-text-link-body></ac:link>전자상거래</li>
<li><ac:link ac:anchor="GA스크립트 태깅 테스트 방법" />GA스크립트 태깅 테스트 방법</li></ol>
<hr />
<p>&nbsp;</p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="5e06894f-582f-4dea-8eb7-903167d48dfc"><ac:parameter ac:name="title">업데이트 정보</ac:parameter><ac:rich-text-body>
<p>Created date: 2017.11.25 by 윤다현</p>
<p>Last update date: 2017.02.23 by 윤다현</p></ac:rich-text-body></ac:structured-macro>
<h2>GA/GTM 속성 적용</h2>
<h3>GA 속성</h3>
<p>&nbsp;<span style="color: rgb(255,0,0);"><strong>HEAD 파일 공통 적용</strong></span></p>
<p>경로:&nbsp;\workspace\hancom\src\main\webapp\WEB-INF\jsp\layout\hancom-layout.jsp</p>
<p><ac:emoticon ac:name="light-on" />&nbsp;주의사항:head태그의 맨 아래쪽에 적용</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>&lt;script&gt;<br /> (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){<br /> (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),<br /> m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)<br /> })(window,document,'script','<a href="https://www.google-analytics.com/analytics.js">https://www.google-analytics.com/analytics.js','ga</a>');</p>
<p>ga('create', 'UA-79918145-1', 'auto');<br /> <br />&lt;/script&gt;</p>
<p>&lt;/head&gt;</p></th></tr></tbody></table>
<p>&nbsp;</p>
<h3>GTM 속성</h3>
<p>&nbsp;<span style="color: rgb(255,0,0);"><strong>HEAD 파일 공통 적용</strong></span></p>
<p>경로:&nbsp;\workspace\hancom\src\main\webapp\WEB-INF\jsp\layout\hancom-layout.jsp</p>
<p><ac:emoticon ac:name="light-on" />&nbsp; 주의사항: body 태그의 바로 아래에 적용</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>&lt;!-- Google Tag Manager --&gt;<br />&lt;noscript&gt;&lt;iframe src=&quot;//<a href="http://www.googletagmanager.com/ns.html?id=GTM-NX7HVS">www.googletagmanager.com/ns.html?id=GTM-NX7HVS</a>&quot;<br />height=&quot;0&quot; width=&quot;0&quot; style=&quot;display:none;visibility:hidden&quot;&gt;&lt;/iframe&gt;&lt;/noscript&gt;<br />&lt;script&gt;(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':<br />new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],<br />j=d.createElement(s),dl=l!='dataLayer'?'&amp;l='+l:'';j.async=true;j.src=<br />'//<a href="http://www.googletagmanager.com/gtm.js?id=">www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f)</a>;<br />})(window,document,'script','dataLayer','GTM-NX7HVS');&lt;/script&gt;<br />&lt;!-- End Google Tag Manager --&gt;</p></th></tr></tbody></table>
<p>&nbsp;</p>
<h2>맞춤측성 설정</h2>
<p>&nbsp;<span style="color: rgb(255,0,0);"><strong>HEAD 파일 공통 적용</strong></span></p>
<p>경로:&nbsp;\workspace\hancom\src\main\webapp\WEB-INF\jsp\layout\hancom-layout.jsp</p>
<p><ac:emoticon ac:name="light-on" />&nbsp; 주의사항: body 태그의 바로 아래에 적용</p>
<p><span style="color: rgb(0,0,255);">*&nbsp;현재 나이와, 통합회원 여부 데이타의 값이 정확하지 않다.&nbsp;</span></p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>&lt;body&gt;</p>
<p>&lt;script type='text/javascript'&gt;<br /> dataLayer = [{<br />&lt;c:choose&gt;<br />&lt;c:when test=&quot;${empty sessionScope.HANCOM_USER_SESSION}&quot; &gt;<br /> 'CD1':'U', // 나이<br /> 'CD2':'U', // 성별<br /> 'CD3':'', // 고객ID<br /> 'CD4':'X', // 로그인여부<br /> 'CD5':'U', // 회원가입일<br /> 'CD6':'U', // 회원유형(개인/기업)<br /> 'CD7':'U', // 특별회원<br /> 'CD8':'X', // 통합회원<br /> 'CD9':'X', // 휴면복귀여부<br />&lt;/c:when&gt;<br />&lt;c:otherwise&gt;<br /> <span style="color: rgb(0,0,255);">'CD1':'${sessionScope.HANCOM_USER_SESSION.age == 0? 'U': sessionScope.HANCOM_USER_SESSION.age}', // 나이</span><br /> 'CD2':'${sessionScope.HANCOM_USER_SESSION.gender}', // 성별<br /> 'CD3':'${sessionScope.HANCOM_USER_SESSION.memSeq}', // 고객ID<br /> 'CD4':'O', // 로그인여부<br /> 'CD5':'${sessionScope.HANCOM_USER_SESSION.regDate}', // 회원가입일<br /> 'CD6':'${(sessionScope.HANCOM_USER_SESSION.memType == '4' || sessionScope.HANCOM_USER_SESSION.memType == '5')? '기업':'개인'}', // 회원유형(개인/기업)<br /> 'CD7':'${sessionScope.HANCOM_USER_SESSION.spmemNames}', // 특별회원<br /><span style="color: rgb(0,0,255);"> 'CD8':'O', // 통합회원</span><br /> 'CD9':'${sessionScope.HANCOM_USER_SESSION.restCanYN == 'Y'? 'O':'X'}', // 휴면복귀여부<br />&lt;/c:otherwise&gt;<br />&lt;/c:choose&gt;<br /> }]; <br /> <br />&lt;/script&gt;</p></th></tr></tbody></table>
<p><ac:emoticon ac:name="yellow-star" />&nbsp;맞춤측정 기준에 대한 변수값의 설정은 아래 화면에서 수정할수 있다. 아래 화면에서 설정한 변수명은 구글분석툴의 데이타 집계시 나오는 라벨링명이 된다.</p>
<p><ac:image ac:border="true" ac:width="1500"><ri:attachment ri:filename="image2016-11-25 14:43:17.png" /></ac:image></p>
<p><a href="https://analytics.google.com/analytics/web/?hl=ko&amp;pli=1#management/Settings/a79918145w119128609p124609257/%3Fm.page%3DCustomDimensions%26m-content-dimensionsContent.rowShow%3D25%26m-content-dimensionsContent.rowStart%3D0%26m-content-dimensionsContent.sortColumnId%3Dindex%26m-content-dimensionsContent.sortDescending%3Dfalse/">https://analytics.google.com/analytics/web/?hl=ko&amp;pli=1#management/Settings/a79918145w119128609p124609257/%3Fm.page%3DCustomDimensions%26m-content-dimensionsContent.rowShow%3D25%26m-content-dimensionsContent.rowStart%3D0%26m-content-dimensionsContent.sortColumnId%3Dindex%26m-content-dimensionsContent.sortDescending%3Dfalse/</a></p>
<h2>이벤트 태깅작업시 유의사항&nbsp;</h2>
<h3>&nbsp;&quot;_ga&quot; 파라미터가 외부링크 주소에 박히는 경우</h3>
<p>GA 가 들어간 사이트에서 외부 페이지로 빠지는 링크에 이벤트 태깅을 적용할시 링크에 _ga 파라미터가 들어가는 이슈가 발생한다. (외부페이지로 넘어갈시 값을 측정하기위해 쿠키 대신 파라미터에 값을 태워 보내는 것이다.)<br />해당 URL에서 파라미터만 제외하기 위해서는 아래 사이트에 기재되어 있는 방법을 써야 한다.</p>
<p><ac:emoticon ac:name="tick" />&nbsp;스크립트단</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<pre>&lt;script type=&quot;text/javascript&quot; src=&quot;/js/uri.js&quot;&gt;&lt;/script&gt; 
&lt;script type=&quot;text/javascript&quot;&gt;
  $(window).load(function() {
  	if (window.location.href.indexOf(&quot;_ga&quot;)!= -1){
   	url = window.location.href.indexOf(&quot;_ga&quot;)!= -1 ? URI(window.location.href).removeSearch(&quot;_ga&quot;) : window.location.href.indexOf(&quot;utm_source&quot;)!= -1?URI(window.location.href).removeSearch(&quot;utm_source&quot;).removeSearch(&quot;utm_medium&quot;).removeSearch(&quot;utm_term&quot;).removeSearch(&quot;utm_content&quot;).removeSearch(&quot;utm_campaign&quot;):window.location.href;            
   	history.replaceState(&quot;state&quot;, &quot;&quot;, url);
  	}
});
&lt;/script&gt;</pre></th></tr></tbody></table>
<p><br />참조:&nbsp;<a href="http://brianshim.com/webtricks/cross-domain-analytics-without-query-string/">http://brianshim.com/webtricks/cross-domain-analytics-without-query-string/</a></p>
<p><span style="font-size: 16.0px;font-weight: bold;">이벤트 태깅시 _ga값이 다운로드 링크에 박히는 경우</span></p>
<p><span style="font-size: 16.0px;font-weight: bold;"><ac:emoticon ac:name="tick" />&nbsp;스크립트 단&nbsp;</span></p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<pre>&lt;script type=&quot;text/javascript&quot;&gt;
    function getDownloadFile(url){
    location.href = url;
  }
&lt;/script&gt;</pre></th></tr></tbody></table>
<p><br /><ac:emoticon ac:name="tick" />&nbsp;마크업단 &nbsp; &nbsp;&nbsp;</p>
<table class="wrapped relative-table" style="width: 62.4432%;"><colgroup><col style="width: 100.0%;" /></colgroup>
<tbody>
<tr>
<th><span>&lt;p class=&quot;btn_area mb50&quot;&gt;&lt;a href=&quot;#none&quot; class=&quot;btn_blue_m&quot; onclick=&quot;ga('send', 'event', 'PC_다운로드','한컴타자_한컴타자연습 소개', $(this).text()); getDownloadFile('</span><a href="http://cdn.hancom.co.kr/pds/taja/HTT2014Online.exe">http://cdn.hancom.co.kr/pds/taja/HTT2014Online.exe</a><span>');&quot;&gt;한컴 타자연습 온라인 버전 다운로드&lt;/a&gt;&lt;/p&gt;</span></th></tr></tbody></table>
<p>&nbsp;</p>
<h2>전자상거래</h2>
<p><ac:emoticon ac:name="tick" />&nbsp;전자상거래 적용범위</p>
<ul>
<li>
<p>PC 정품전환 &nbsp;</p>
<table class="relative-table wrapped" style="width: 48.6345%;"><colgroup><col style="width: 12.3206%;" /><col style="width: 65.1914%;" /><col style="width: 22.488%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>위치</p></th>
<th style="text-align: center;">
<p>파일명/경로</p></th>
<th colspan="1" style="text-align: center;">전자상거래 코드 적용여부</th></tr>
<tr>
<td>메인화면</td>
<td>
<p>upSales2.jsp</p>
<p>\hancom\src\main\webapp\WEB-INF\jsp\hancom\goods</p></td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td>로그인</td>
<td>loginView_mini.jsp \hancom\src\main\webapp\WEB-INF\jsp\hancom</td>
<td colspan="1" style="text-align: center;"><span>X</span></td></tr>
<tr>
<td>회원결제</td>
<td>orderPayMini.jsp \hancom\src\main\webapp\WEB-INF\jsp\hancom\order</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1">비회원결제</td>
<td colspan="1">orderPayNomem.jsp \hancom\src\main\webapp\WEB-INF\jsp\hancom\order</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1">결제완료</td>
<td colspan="1">orderCompleteMini.jsp <span>\hancom\src\main\webapp\WEB-INF\jsp\hancom\order</span></td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr></tbody></table></li>
<li>
<p>PC 구매페이지</p>
<table class="relative-table wrapped" style="width: 48.344%;"><colgroup><col /><col /><col /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>위치</p></th>
<th style="text-align: center;">
<p>파일명/경로</p></th>
<th colspan="1" style="text-align: center;">전자상거래 코드 적용여부</th></tr>
<tr>
<td>제품상세</td>
<td>
<p>goodsView.jsp</p>
<p>\hancom\src\main\webapp\WEB-INF\jsp\hancom\goods</p></td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td>회원결제</td>
<td>orderPay.jsp \hancom\src\main\webapp\WEB-INF\jsp\hancom\order</td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td colspan="1">비회원결제</td>
<td colspan="1">orderPayNomem.jsp \hancom\src\main\webapp\WEB-INF\jsp\hancom\order</td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td colspan="1">결제완료</td>
<td colspan="1">orderComplete.jsp <span>\hancom\src\main\webapp\WEB-INF\jsp\hancom\order</span></td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td colspan="1">회원 장바구니</td>
<td colspan="1"><span>myCartList.jsp </span> \hancom\src\main\webapp\WEB-INF\jsp\hancom\mypage</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1"><span>회원 주문현황</span></td>
<td colspan="1"><span>myOrderList.jsp</span> \hancom\src\main\webapp\WEB-INF\jsp\hancom\mypage</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1"><span>비회원 장바구니</span></td>
<td colspan="1"><span>nomemCartList.jsp </span> \hancom\src\main\webapp\WEB-INF\jsp\hancom\mypage\</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1"><span>비회원 주문현황</span></td>
<td colspan="1"><span>nomemOrderList.jsp</span> \hancom\src\main\webapp\WEB-INF\jsp\hancom\mypage\</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr></tbody></table></li>
<li>
<p>Mobile 구매페이지</p>
<table class="relative-table wrapped" style="width: 49.3318%;"><colgroup><col style="width: 15.9198%;" /><col style="width: 57.1934%;" /><col style="width: 26.8868%;" /></colgroup>
<tbody>
<tr>
<th style="text-align: center;">
<p>위치</p></th>
<th style="text-align: center;">
<p>파일명/경로</p></th>
<th colspan="1" style="text-align: center;">전자상거래 코드 적용여부</th></tr>
<tr>
<td>제품 상세</td>
<td>
<p>goodsView.jsp</p>
<p>\hancom\src\main\webapp\WEB-INF\jsp\mobile\goods\</p></td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td>회원 결제</td>
<td>orderPay.jsp \hancom\src\main\webapp\WEB-INF\jsp\mobile\order\</td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td colspan="1">회원 결제완료</td>
<td colspan="1">orderComplete.jsp \hancom\src\main\webapp\WEB-INF\jsp\mobile\order\</td>
<td colspan="1" style="text-align: center;">O</td></tr>
<tr>
<td colspan="1">회원 구매현황</td>
<td colspan="1">myCartList.jsp \hancom\src\main\webapp\WEB-INF\jsp\mobile\mypage</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1">회원 구매취소</td>
<td colspan="1">myOrderCancel.jsp \hancom\src\main\webapp\WEB-INF\jsp\mobile\mypage\</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr>
<tr>
<td colspan="1">회원 반품</td>
<td colspan="1">myOrderReturn.jsp \hancom\src\main\webapp\WEB-INF\jsp\mobile\mypage\</td>
<td colspan="1" style="text-align: center;"><span>O</span></td></tr></tbody></table></li></ul>
<h3>전자상거래 1단계</h3>
<p>경로:\workspace\hancom\src\main\webapp\WEB-INF\jsp\hancom\goods\goodsView.jsp</p>
<h4>구매하기 버튼 클릭시</h4>
<p><ac:emoticon ac:name="tick" />&nbsp;마크업단</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>&lt;a href=&quot;#&quot; onclick=&quot;goPay(); return false;&quot; class=&quot;btn_blue_m&quot;&gt;구매하기&lt;/a&gt;</th></tr></tbody></table>
<p><ac:emoticon ac:name="tick" /><span>&nbsp;스크립트 단&nbsp;</span></p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>function goPay(){<br /><span style="color: rgb(0,0,255);"> dataLayer.push({</span><br /><span style="color: rgb(0,0,255);"> 'event': 'checkout',</span><br /><span style="color: rgb(0,0,255);"> 'ecommerce': {</span><br /><span style="color: rgb(0,0,255);"> 'checkout': {</span><br /><span style="color: rgb(0,0,255);"> 'actionField': {'step': 1 },</span><br /><span style="color: rgb(0,0,255);"> 'products': [{</span><br /><span style="color: rgb(0,0,255);"> 'name': '${goods.GOODS_NM}', // 상품명</span><br /><span style="color: rgb(0,0,255);"> 'id': '${goods.GOODS_SEQ}', // 상품코드</span><br /><span style="color: rgb(0,0,255);"> 'price': ${goods.GOODS_COST}, // 상품 단가</span><br /><span style="color: rgb(0,0,255);"> 'brand': '${goods.MAKER} / ${goods.SPLY_COMP}', // 브랚드</span><br /><span style="color: rgb(0,0,255);"> 'category': '${goods.CTGR_NM}', //카테고리</span><br /><span style="color: rgb(0,0,255);"> 'variant': $('select#goods_opt_snum').find('option:selected').val()==&quot;&quot; || $('select#goods_opt_snum').find('option:selected').val()==undefined?'X':$('select#goods_opt_snum').find('option:selected').text(), // 옵션</span><br /><span style="color: rgb(0,0,255);"> 'quantity': Number($('#goods_qty').val()), //수량</span><br /><span style="color: rgb(0,0,255);"> 'dimension11': '${opt_nm1}', //운영체제</span><br /><span style="color: rgb(0,0,255);"> 'dimension12': '${opt_nm2}', //사용공간</span><br /><span style="color: rgb(0,0,255);"> 'dimension13': '${opt_nm3}', //배송형태</span><br /><span style="color: rgb(0,0,255);"> 'dimension14': '${opt_nm4}', //PC수</span><br /><span style="color: rgb(0,0,255);"> 'dimension15': '${opt_nm5}' //사용기간 </span><br /><span style="color: rgb(0,0,255);"> }]</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> });</span></p>
<p>}</p></th></tr></tbody></table>
<h4><ac:emoticon ac:name="yellow-star" />Dimension*이라고 적힌 값들은 구글분석툴 속성창에서 별도 셋팅한 변수값들이다. 변수값에 대한 값 자체를 변경하고자 할 경우에는 아래 경로에서 설정값 수정을 해주어야 한다.</h4>
<p><span style="color: rgb(255,0,0);">아래 화면의 지수값이 Dimension뒤의 숫자값과 매칭된다.</span></p>
<p><ac:image ac:border="true" ac:width="1500"><ri:attachment ri:filename="image2016-11-25 14:43:17.png" /></ac:image></p>
<p><a href="https://analytics.google.com/analytics/web/?hl=ko&amp;pli=1#management/Settings/a79918145w119128609p124609257/%3Fm.page%3DCustomDimensions%26m-content-dimensionsContent.rowShow%3D25%26m-content-dimensionsContent.rowStart%3D0%26m-content-dimensionsContent.sortColumnId%3Dindex%26m-content-dimensionsContent.sortDescending%3Dfalse/">https://analytics.google.com/analytics/web/?hl=ko&amp;pli=1#management/Settings/a79918145w119128609p124609257/%3Fm.page%3DCustomDimensions%26m-content-dimensionsContent.rowShow%3D25%26m-content-dimensionsContent.rowStart%3D0%26m-content-dimensionsContent.sortColumnId%3Dindex%26m-content-dimensionsContent.sortDescending%3Dfalse/</a></p>
<h4>장바구니 버튼 클릭시</h4>
<p><ac:emoticon ac:name="tick" />&nbsp;마크업단</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>&lt;a href=&quot;#&quot; onclick=&quot;addCart(); return false;&quot; class=&quot;btn_gray_m&quot;&gt;장바구니&lt;/a&gt;</th></tr></tbody></table>
<p>&nbsp;</p>
<p><ac:emoticon ac:name="tick" />&nbsp;스크립트 단&nbsp;</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>function addCart(){</p>
<p><span style="color: rgb(0,0,255);">dataLayer.push({</span><br /><span style="color: rgb(0,0,255);"> 'event': 'addToCart',</span><br /><span style="color: rgb(0,0,255);"> 'ecommerce': {</span><br /><span style="color: rgb(0,0,255);"> 'add': { // 장바구니 추가</span><br /><span style="color: rgb(0,0,255);"> 'products': [{</span><br /><span style="color: rgb(0,0,255);"> 'name': '${goods.GOODS_NM}', // 상품명</span><br /><span style="color: rgb(0,0,255);"> 'id': '${goods.GOODS_SEQ}', // 상품코드</span><br /><span style="color: rgb(0,0,255);"> 'price': ${goods.GOODS_COST}, // 상품 단가</span><br /><span style="color: rgb(0,0,255);"> 'brand': '${goods.MAKER} / ${goods.SPLY_COMP}', // 브랚드</span><br /><span style="color: rgb(0,0,255);"> 'category': '${goods.CTGR_NM}', //카테고리</span><br /><span style="color: rgb(0,0,255);"> 'variant': $('select#goods_opt_snum').find('option:selected').val()==&quot;&quot; || $('select#goods_opt_snum').find('option:selected').val()==undefined?'X':$('select#goods_opt_snum').find('option:selected').text(), // 옵션</span><br /><span style="color: rgb(0,0,255);"> 'quantity': Number($('#goods_qty').val()), //수량</span><br /><span style="color: rgb(0,0,255);"> 'dimension11': '${opt_nm1}', //운영체제</span><br /><span style="color: rgb(0,0,255);"> 'dimension12': '${opt_nm2}', //사용공간</span><br /><span style="color: rgb(0,0,255);"> 'dimension13': '${opt_nm3}', //배송형태</span><br /><span style="color: rgb(0,0,255);"> 'dimension14': '${opt_nm4}', //PC수</span><br /><span style="color: rgb(0,0,255);"> 'dimension15': '${opt_nm5}' //사용기간 </span><br /><span style="color: rgb(0,0,255);"> }]</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> });</span></p>
<p>}</p></th></tr></tbody></table>
<h3>전자상거래 2단계</h3>
<p>경로:: workspace\hancom\src\main\webapp\WEB-INF\jsp\hancom\order\orderPay.jsp</p>
<p><span style="color: rgb(255,0,0);">붉은 글자는 제품정보 항목중 필수 이다. 그러나 여타 값들의 경우 구글분석툴의 집계 데이터의 계산식에 활용되는 값이므로 <span style="color: rgb(255,0,0);">가능한 &nbsp;</span>dimension을 제외한 <span style="color: rgb(255,0,0);">모든 값을 반드시 넣어주어야 한다.</span>&nbsp;</span></p>
<p><ac:emoticon ac:name="tick" />&nbsp;마크업단</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>&lt;a href=&quot;#&quot; onclick=&quot;paymentCall(); return false;&quot; class=&quot;btn_blue_m&quot;&gt;결제하기&lt;/a&gt;</th></tr></tbody></table>
<p><ac:emoticon ac:name="tick" />&nbsp;스크립트 단&nbsp;</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p><span>&lt;script&gt;</span></p>
<p>function paymentCall(){</p>
<p><span style="color: rgb(0,0,255);">dataLayer.push({</span><br /><span style="color: rgb(0,0,255);"> 'event': 'checkout',</span><br /><span style="color: rgb(0,0,255);"> 'ecommerce': {</span><br /><span style="color: rgb(0,0,255);"> 'checkout': { // 장바구니 추가</span><br /><span style="color: rgb(0,0,255);"> 'actionField' : {'step' : 2,'option' :$('input[name=pay_cd]:checked').next().text()},</span><br /><span style="color: rgb(0,0,255);"> 'products': datas</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> }</span><br /><span style="color: rgb(0,0,255);"> });</span></p>
<p>}</p>
<p><span> &lt;/script&gt;</span></p>
<p>&lt;script&gt;<br /><span style="color: rgb(0,0,255);"> datas</span>.push({<br /><span style="color: rgb(255,0,0);"> 'name': '${goods.GOODS_NM}', // 상품명</span><br /><span style="color: rgb(255,0,0);"> 'id': '${goods.GOODS_SEQ}', // 상품코드</span><br /> 'price': ${goods.GOODS_COST}, // 상품 단가<br /> 'brand': '${goods.MAKER} / ${goods.SPLY_COMP}', // 브랚드<br /> 'category': '${goods.CTGR_NM}', //카테고리<br /> 'variant': '${not empty goods.OPT_NM and goods.OPT_NM ne &quot;기본&quot;?goods.OPT_NM:&quot;X&quot;}', // 옵션<br /> 'quantity': ${goods.GOODS_QTY}, //수량<br /> 'dimension11': opt_nm[0], //운영체제<br /> 'dimension12': opt_nm[1], //사용공간<br /> 'dimension13': opt_nm[3], //배송형태<br /> 'dimension14': opt_nm[4], //PC수<br /> 'dimension15': opt_nm[5] //사용기간<br /> });<br /> &lt;/script&gt;</p></th></tr></tbody></table>
<h3>전자상거래 3단계</h3>
<p>경로:&nbsp;\workspace\hancom\src\main\webapp\WEB-INF\jsp\hancom\order\orderComplete.jsp</p>
<p><span style="color: rgb(255,0,0);"><span style="color: rgb(255,0,0);">붉은 글자는 제품정보 항목중 필수 이다. 그러나 여타 값들의 경우 구글분석툴의 집계 데이터의 계산식에 활용되는 값이므로&nbsp;</span><span style="color: rgb(255,0,0);">가능한 &nbsp;</span><span style="color: rgb(255,0,0);">dimension을 제외한&nbsp;</span><span style="color: rgb(255,0,0);">모든 값을 반드시 넣어주어야 한다.</span><span style="color: rgb(255,0,0);">&nbsp;</span></span></p>
<p><ac:emoticon ac:name="tick" />&nbsp;스크립트 단&nbsp;</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th>
<p>&lt;script&gt;<br /> <br /><span style="color: rgb(0,0,255);"> datas</span>.push({<br /><span style="color: rgb(255,0,0);"> 'name': '${order.GOODS_NM}', // 상품명</span><br /><span style="color: rgb(255,0,0);"> 'id': '${order.GOODS_SEQ}', // 상품코드</span><br /> 'price': ${order.GOODS_COST}, // 상품 단가<br /> 'brand': '${order.MAKER} / ${order.SPLY_COMP}', // 브랚드<br /> 'category': '${order.CTGR_NM}', //카테고리<br /> 'variant': '${order.OPT_NM eq null or order.OPT_NM eq &quot;&quot;?&quot;X&quot;:order.OPT_NM}', // 옵션<br /> 'quantity': ${order.GOODS_QTY}, //수량<br /> 'dimension11': '${opt_nm1}', //운영체제<br /> 'dimension12': '${opt_nm2}', //사용공간<br /> 'dimension13': '${opt_nm3}', //배송형태<br /> 'dimension14': '${opt_nm4}', //PC수<br /> 'dimension15': '${opt_nm5}', //사용기간 <br /> &lt;c:if test=&quot;${mainPayInfo.PAYMT_CD eq '01'}&quot;&gt;<br /> 'dimension16': '${mainPayInfo.PAYMT_TEXT}카드'<br /> &lt;/c:if&gt;<br /> &lt;c:if test=&quot;${mainPayInfo.PAYMT_CD ne '01'}&quot;&gt;<br /> 'dimension16': '${mainPayInfo.PAYMT_TEXT}'<br /> &lt;/c:if&gt;<br /> });<br /> &lt;/script&gt;</p>
<p>&lt;script&gt;<br /> shipping = Number(${totDlvryAmt});<br /> revenue = Number(${totGoodsAmt})-Number(${totDcAmt})+Number(${totDlvryAmt});<br /> order_id = '${order_id}'<br /> dataLayer.push({<br /> 'ecommerce': {<br /> 'purchase': {<br /> 'actionField' : {<br /> 'id': order_id, // 주문ID<br /> 'revenue': revenue, // 전체 주문총액 (세금,배송료 포함)<br /> 'shipping': shipping, // 베송료<br /> &lt;c:forEach var=&quot;pay&quot; items=&quot;${payList}&quot; varStatus=&quot;loop&quot;&gt;<br /> &lt;c:if test=&quot;${pay.PAYMT_CD eq '06' or pay.PAYMT_CD eq '05'}&quot;&gt;<br /> 'coupon': '${pay.PAYMT_TEXT}'<br /> &lt;/c:if&gt;<br /> &lt;/c:forEach&gt;<br /> },<br /> 'products': datas<br /> }<br /> }<br /> });<br />&lt;/script&gt;</p></th></tr></tbody></table>
<p>&nbsp;</p>
<h2>GA스크립트 태깅 테스트 방법&nbsp;</h2>
<p><span style="color: rgb(38,38,38);">개발작업중 스크립트 정상동작 확인하는 방법입니다.</span></p>
<p><span style="color: rgb(38,38,38);">무료툴을 이용한 확인방법: &quot;<span style="color: rgb(38,38,38);">WASP.inspector&quot;</span></span></p>
<p><span style="color: rgb(38,38,38);">다운로드 경로:&nbsp;<a href="https://chrome.google.com/webstore/detail/waspinspector-analytics-s/niaoghengfohplclhbjnjheodgkejpih?hl=ko">https://chrome.google.com/webstore/detail/waspinspector-analytics-s/niaoghengfohplclhbjnjheodgkejpih?hl=ko</a></span></p>
<p><span style="color: rgb(38,38,38);"><br /></span></p>
<p><span style="color: rgb(38,38,38);"><span style="color: rgb(38,38,38);"><ac:emoticon ac:name="yellow-star" />&quot;</span><span style="color: rgb(38,38,38);">WASP.inspector&quot; &nbsp;확인시 팁: 책갈피는 로드정보, 번개표시는 click 이벤트를 의미한다.</span></span></p>
<p><span style="color: rgb(38,38,38);"><ac:image><ri:attachment ri:filename="image2016-11-25 14:37:0.png" /></ac:image></span></p>
<p><span style="color: rgb(38,38,38);"><ac:emoticon ac:name="tick" />&nbsp;&quot;</span><span style="color: rgb(38,38,38);">WASP.inspector&quot; 를 활성화한 화면 -화면 F12키로 개발자 도구에서 확인가능</span></p>
<p><ac:image ac:border="true" ac:height="843" ac:width="1500"><ri:attachment ri:filename="image2016-11-25 14:32:52.png" /></ac:image></p>
<p><span style="color: rgb(38,38,38);"><ac:emoticon ac:name="tick" />&nbsp;&quot;</span><span style="color: rgb(38,38,38);">WASP.inspector&quot; 를 활성화한 화면 - 우측 화면에 디테일 정보들이 노출된다.</span></p>
<p><ac:image ac:border="true" ac:height="843" ac:width="1500"><ri:attachment ri:filename="image2016-11-25 14:35:17.png" /></ac:image></p>
<p>&nbsp;</p>
