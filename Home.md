<망언집>

1. 투입 시점에, 고객있는 자리에서 두 번이나 
   - "좋은 인력 싸게 계약 잘했습니다."

2. 프로젝트 초창기, 차부부문장 고객회의 끝나고, 의견 제시했더니, 
   - "잘난 척 하지 마시구요!"

3. 4월 경 중간보고 문서 요청 시
   -  "중간보고 잘 안되면, 다음 달 월급 안 나간다!"

4. 페브릭 업무협의시 질문했는데, "이 친구가 뭔가 혼선이 있습니다!"

5. 반말 찍찍하는건 수차례, 여러 번에 걸쳐서 
   - "원영록, 일로 와봐!!!"

6. PM이 직접 NIP 개념모델 작성해서 저에게 설명해 준 후에 
   - "이것도 이해 못하면, 실력이 없는거야!"


7. 투입시점에는 "정규화 등 규칙 잘 지켜달라!"  개발 진행 시 "모델링 너무 타이트하게 하지 말라!"고 수차례 당부 했으면서, 
   -   이제 와서 "원칙이 없고, 일관성이 없어, 왜 이랬다 저랬다 해!"

8. "시스템" 주제영역을 "시스템공통" 으로 바꾸라고 상무님이 요청했다고 얘기하니깐,
   - "원영록, 앞으로 그런식으로 이야기 하지마!"

9. 나는 프로젝트 참여를 비지니스 파트너 관계라고 생각하는데,
   - 김성신PM은 주종관계로 생각하는 듯 하다!




https://blockexplorer.minepi.com/mainnet/accounts/GASWBDATCXXIUGHR7DWSFAAONZB2L5NFMBTDCYQQ2TQLRQNCTKJ2AODM

GASWBDATCXXIUGHR7DWSFAAONZB2L5NFMBTDCYQQ2TQLRQNCTKJ2AODM

|#|채널명......|신뢰도|업로드빈도..|시청빈도.|시청이유..........|
|--|--|--|--|--|--|
|1|아이언페이스|..100%|한달에 1번..|무조건 봄|정확한Fact기반....|
|2|다오월드....|..100%|1주일에 2번.|무조건 봄|정확한Fact기반....|
|3|9기재.......|..100%|수개월에 1번|무조건 봄|정확한Fact기반....|
|4|우승택..... |...90%|거의 매일...|거의 봄..|개인적 경험치 기반|
|5|파코월드....|...70%|거의 매일...|거의 봄..|AI 목소리에 나름..|
|6|킴시황TV....|...80%|거의 매일...|가끔 봄..|추측성 보도자료...|
|7|주플릭스....|..100%|한달에 1번..|가끔 봄..|정확한Fact기반....|
|8|파이TV......|...50%|일주일에 1회|잘  안봄.|목소리가 싫어서...|
|9|Lee ACE.....|...30%|거의 매일...|거의 안봄|유치한 견해.......|


계층쿼리 - 조직도

CREATE TABLE HTABLE (
	  DEPT_NO      int NOT  NULL
	, DEPT_NM      nvarchar (500) NOT NULL
	, UP_DEPT_NO   int NOT  NULL
	, JOIN_DT      DATETIME
)

INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (1, '총무부', 0, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (2, '인사부', 0, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (3, '자재부', 0, getdate());

INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (4, '총무1팀', 1, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (5, '총무2팀', 1, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (6, '총무3팀', 1, getdate());

INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (7, '인사1팀', 2, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (8, '인사2팀', 2, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (9, '인사3팀', 2, getdate());

INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (10, '인사1팀', 3, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (11, '인사2팀', 3, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (12, '인사3팀', 3, getdate());


INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (13, '총무1과', 4, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (14, '총무2과', 4, getdate());
INSERT INTO HTABLE (DEPT_NO	, DEPT_NM	, UP_DEPT_NO	, JOIN_DT)  VALUES (15, '총무3과', 4, getdate());



SELECT B.DEPT_NM  AS UP_DEPT_NM
     , B.DEPT_NO  AS UP_DEPT_NO
     , A.DEPT_NM
     , A.DEPT_NO
  FROM HTABLE A JOIN HTABLE B ON A.UP_DEPT_NO = B.DEPT_NO
 ORDER BY B.UP_DEPT_NO;


SELECT * FROM HTABLE;

WITH DEPT_CTE AS 
    ( SELECT DEPT_NO
           , DEPT_NM
           , UP_DEPT_NO 
           , 0 AS LEVEL 
           , CONVERT(VARCHAR(500), FORMAT(DEPT_NO,'00000')) AS CD_PATH 
        FROM HTABLE WITH(NOLOCK) 
       UNION ALL 
      SELECT DT.DEPT_NO
           , DT.DEPT_NM
           , DT.UP_DEPT_NO 
           , DC.LEVEL + 1 
           , CONVERT(VARCHAR(500), DC.CD_PATH + '>' +　CONVERT(VARCHAR, FORMAT(DT.DEPT_NO,'00000'))) AS CD_PATH 
        FROM HTABLE DT WITH(NOLOCK) INNER JOIN DEPT_CTE DC ON DC.DEPT_NO = DT.UP_DEPT_NO
    ) 
SELECT replicate('    ', LEVEL) + DEPT_NM AS 상품명 
     , DEPT_NO        as 카테고리번호
     , DEPT_NM        as 카테고리명
     , UP_DEPT_NO     as 상위카테고리번호
     , LEVEL          as 레벨
  FROM DEPT_CTE WITH(NOLOCK) 
 ORDER BY CD_PATH












시가총액 위키 - 
https://namu.wiki/w/%EC%8B%9C%EA%B0%80%EC%B4%9D%EC%95%A1



팩트로 말하는 파이코인 시총의 힘!

파이코인의 시가 0.7달러가 우습게 보이시나요?


팩트 1.
   - 18조 : $2 오픈시점의 파이코인의 시총 (2025년 02월 20일)
   - 20조 : LG전자
   - 18조 : 대한항공

팩트 2. 
20위, LG전자가 67년만에 달성한 성과를,
파이 네트워크는 6년 만에 달성하다!













허접한 찌라시에 흔들리지 맙시다!
지금의 파이 가치에 실망하지 맙시다!

니서방은 지금, 우리가 상상도 하지 못하는 거대한 프로젝트를 진행하고 있습니다.

<프로젝트의 3요소>
1. 사람 - 파이오니어 & 생태계
2. 자본 - 파이 재단의 보이지 않는 힘
3. 시간 - 존버하는 사람많이 강한 놈이 될 것입니다.^^
<- IT 25년차가 바라보는 관점

파이의 미래를 우리의 배경 지식에 가두지 맙시다!
신뢰하지 못하는 나의 좁은 식견을 돌아 봅시다!
인내하지 못하는 나의 인내심을 책망합시다!

스스로 진성이라 외치고 싶은 분은,
동냥은 못 할 망정 쪽빡은 깨지 맙시다.^^

묵묵히 그들의 프로젝트를 지켜봅시다요!


그리고,
다같이 살아 남아 강한 놈 되자구요.ㅋㅋ



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;}
.xl66
	{text-align:center;
	border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;}
.xl68
	{color:white;
	font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:#E97132;
	mso-pattern:black none;}
.xl69
	{color:#006100;
	border:.5pt solid windowtext;
	background:#C6EFCE;
	mso-pattern:black none;}
.xl70
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl71
	{font-weight:700;
	border:.5pt solid windowtext;
	background:#94DCF8;
	mso-pattern:black none;}
.xl72
	{color:#006100;
	border:.5pt solid windowtext;
	background:#C6EFCE;
	mso-pattern:black none;
	white-space:normal;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


국가공인 SQLP 자격검정 핵심노트 I & II |   |   |   |   |  
-- | -- | -- | -- | -- | --
구분 | 장 | 과목 | 상세 내용 | 개관식 | 단답형 | 서술형 | 합계
1권 | 1장 | SQL 수행 구조 | 데이터베이스   아키텍쳐     SQL 처리 과정     데이터베이스 I/O 메커니즘 | 25 | 3 | 0 | 28
1권 | 2장 | SQL 분석 도구 | 예상   실행계획     SQL 트레이스     응답 시간 분석 | 13 | 11 | 0 | 24
1권 | 3장 | 인덱스 튜닝 | 인덱스   기본 원리     테이블 엑세스 최소화     인덱스 스캔 효율화     인덱스 설계 | 54 | 4 | 8 | 66
1권 | 4장 | 조인 튜닝 | NL   조인     소트 머지 조인     해시 조인     스칼라 서브쿼리     고급 조인 기법 | 31 | 5 | 24 | 60
1권 | 5장 | SQL 옵티마이저 | SQL  옵티마이징 원리     SQL 공유 및 재사용     쿼리 변환 | 31 | 7 | 7 | 45
2권 | 6장 | 고급  SQL튜닝 I | 소트   튜닝     DML 튜닝     데이터베이스 CALL 최소화 | 80 | 5 | 33 | 118
2권 | 6장 | 고급  SQL튜닝 II | 파티셔닝     대용량 배치 프로그램 튜닝     고급 SQL 활용 |   |   |   | 0
2권 | 7장 | Lock과 트랜잭션 동시성 제어 | Lock     트랜잭션     동시성 제어 | 35 | 3 | 0 | 38
2권 | 8장 | 실전모의고사 I | 과목 III SQL 고급 활용 및 튜닝 | 34 | 6 | 2 | 42
2권 | 8장 | 실전모의고사 II |   | 34 | 6 | 2 | 42
. | . | . | 합계 | 337 | 50 | 76 | 463



</body>

</html>








<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:10.0pt;}
.xl64
	{font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl65
	{font-size:10.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt hairline windowtext;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{font-size:10.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"Short Date";
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt hairline windowtext;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{font-size:10.0pt;
	font-weight:700;
	mso-number-format:"Short Date";
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt hairline windowtext;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{font-size:10.0pt;
	font-weight:700;
	mso-number-format:"Short Date";
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt hairline windowtext;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{color:#0088FE;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl71
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl72
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt hairline windowtext;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl73
	{color:#00C49F;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl74
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:right;
	border:.5pt hairline windowtext;
	white-space:normal;}
.xl75
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border:.5pt hairline windowtext;
	white-space:normal;}
.xl76
	{color:red;
	font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border:.5pt hairline windowtext;
	white-space:normal;}
.xl77
	{color:red;
	font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt hairline windowtext;
	border-right:none;
	border-bottom:.5pt hairline windowtext;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl78
	{color:#FFBB28;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl79
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt hairline windowtext;
	border-right:none;
	border-bottom:.5pt hairline windowtext;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl80
	{color:#FF8042;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl81
	{color:#8884D8;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl82
	{color:#FF6B6B;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl83
	{color:#6BCB77;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:.5pt hairline windowtext;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl84
	{color:#4D96FF;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:none;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl85
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:right;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl86
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt hairline windowtext;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl87
	{font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:right;
	border-top:.5pt hairline windowtext;
	border-right:none;
	border-bottom:1.0pt solid black;
	border-left:.5pt hairline windowtext;
	white-space:normal;}
.xl88
	{font-size:10.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:.5pt hairline windowtext;
	background:#A6A6A6;
	mso-pattern:black none;
	white-space:normal;}
.xl89
	{font-size:10.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid black;
	border-left:.5pt hairline windowtext;
	background:#A6A6A6;
	mso-pattern:black none;
	white-space:normal;}
.xl90
	{font-size:12.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	border-top:1.0pt solid black;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:none;
	background:#A6A6A6;
	mso-pattern:black none;
	white-space:normal;}
.xl91
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid black;
	border-right:.5pt hairline windowtext;
	border-bottom:1.0pt solid black;
	border-left:none;
	background:#A6A6A6;
	mso-pattern:black none;
	white-space:normal;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


카테고리 | 잔액범위 | 2025-03-27 | 2025-03-31 | 2025-04-03 | 2025-04-04 | 2025-04-07 | 2025-04-08 | 2025-04-09 | 2025-04-10 | 2025-04-11
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
고래 | +10,000,000π | 16 | 15 | 15 | 18 | 22 | 22 | 22 | 22 | 22
상어 | 1,000,000-10,000,000π | 10,007 | 10,008 | 10,008 | 10,005 | 10,006 | 10,006 | 10,006 | 10,007 | 10,007
돌고래 | 100,000-1,000,000π | 286 | 286 | 283 | 280 | 284 | 282 | 282 | 281 | 282
참치 | 10,000-100,000π | 5,619 | 5,633 | 5,649 | 5,681 | 5,652 | 5,640 | 5,646 | 5,658 | 5,669
물고기 | 1,000-10,000π | 156,700 | 156,964 | 157,435 | 157,680 | 158,087 | 158,156 | 158,274 | 158,296 | 158,382
새우 | 100-1,000π | 897,160 | 897,021 | 897,410 | 897,766 | 899,384 | 899,508 | 899,542 | 899,291 | 898,833
플랑크톤 | 10-100π | 1,096,264 | 1,097,157 | 1,097,086 | 1,097,398 | 1,098,621 | 1,099,135 | 1,099,180 | 1,098,992 | 1,098,512
미생물 | 0-10π | 10,341,854 | 10,340,881 | 10,366,341 | 10,367,325 | 10,622,387 | 10,678,996 | 10,719,347 | 10,750,648 | 10,823,975
전체 | 합계 | 12,507,906 | 12,507,965 | 12,534,227 | 12,536,144 | 12,794,443 | 12,851,745 | 12,892,299 | 12,923,192 | 12,995,682



</body>

</html>










<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{mso-number-format:"_-* \#\,\#\#0\.0000_-\;\\-* \#\,\#\#0\.0000_-\;_-* \0022-\0022_-\;_-\@_-";}
.xl66
	{mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;}
.xl67
	{mso-number-format:"_-* \#\,\#\#0\.000_-\;\\-* \#\,\#\#0\.000_-\;_-* \0022-\0022_-\;_-\@_-";}
.xl68
	{mso-number-format:"_-* \#\,\#\#0\.0000000_-\;\\-* \#\,\#\#0\.0000000_-\;_-* \0022-\0022_-\;_-\@_-";}
.xl69
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.0000_-\;\\-* \#\,\#\#0\.0000_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl70
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.000_-\;\\-* \#\,\#\#0\.000_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl71
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.0000000_-\;\\-* \#\,\#\#0\.0000000_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl72
	{font-weight:700;
	mso-number-format:"_-\\$* \#\,\#\#0\.00_ \;_-\\$* \\-\#\,\#\#0\.00\\ \;_-\\$* \0022-\0022??_ \;_-\@_ ";
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl73
	{font-weight:700;
	mso-number-format:"mm\0022월\0022\\ dd\0022일\0022";
	text-align:center;
	border:.5pt solid windowtext;}
.xl74
	{mso-number-format:"_-\\$* \#\,\#\#0\.00_ \;_-\\$* \\-\#\,\#\#0\.00\\ \;_-\\$* \0022-\0022??_ \;_-\@_ ";
	border:.5pt solid windowtext;}
.xl75
	{mso-number-format:"_-\0022₩\0022* \#\,\#\#0\.0000_-\;\\-\0022₩\0022* \#\,\#\#0\.0000_-\;_-\0022₩\0022* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl76
	{mso-number-format:"_-\[$₱-3409\]* \#\,\#\#0\.00_-\;\\-\[$₱-3409\]* \#\,\#\#0\.00_-\;_-\[$₱-3409\]* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl77
	{mso-number-format:"_-* \#\,\#\#0\.0000000_-\;\\-* \#\,\#\#0\.0000000_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl78
	{font-weight:700;
	mso-number-format:"mm\0022월\0022\\ dd\0022일\0022";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl79
	{color:red;
	font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.000_-\;\\-* \#\,\#\#0\.000_-\;_-* \0022-\0022_-\;_-\@_-";}
.xl80
	{color:#E97132;
	font-weight:700;
	mso-number-format:"mm\0022월\0022\\ dd\0022일\0022";
	text-align:center;
	border:.5pt solid windowtext;}
.xl81
	{mso-number-format:"_-\\$* \#\,\#\#0\.00000000_ \;_-\\$* \\-\#\,\#\#0\.00000000\\ \;_-\\$* \0022-\0022??_ \;_-\@_ ";
	border:.5pt solid windowtext;}
.xl82
	{mso-number-format:"_-\\$* \#\,\#\#0\.00000000_ \;_-\\$* \\-\#\,\#\#0\.00000000\\ \;_-\\$* \0022-\0022??_ \;_-\@_ ";
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl83
	{color:#E97132;
	mso-number-format:"_-\\$* \#\,\#\#0\.00000000_ \;_-\\$* \\-\#\,\#\#0\.00000000\\ \;_-\\$* \0022-\0022??_ \;_-\@_ ";
	border:.5pt solid windowtext;}
.xl84
	{font-weight:700;
	mso-number-format:"_-\0022₩\0022* \#\,\#\#0\.000_-\;\\-\0022₩\0022* \#\,\#\#0\.000_-\;_-\0022₩\0022* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl85
	{mso-number-format:"_-\0022₩\0022* \#\,\#\#0\.000_-\;\\-\0022₩\0022* \#\,\#\#0\.000_-\;_-\0022₩\0022* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl86
	{mso-number-format:"_-\0022₩\0022* \#\,\#\#0\.000_-\;\\-\0022₩\0022* \#\,\#\#0\.000_-\;_-\0022₩\0022* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl87
	{color:#E97132;
	mso-number-format:"_-\0022₩\0022* \#\,\#\#0\.000_-\;\\-\0022₩\0022* \#\,\#\#0\.000_-\;_-\0022₩\0022* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl88
	{font-weight:700;
	mso-number-format:"_-\[$₱-3409\]* \#\,\#\#0\.000_-\;\\-\[$₱-3409\]* \#\,\#\#0\.000_-\;_-\[$₱-3409\]* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl89
	{mso-number-format:"_-\[$₱-3409\]* \#\,\#\#0\.000_-\;\\-\[$₱-3409\]* \#\,\#\#0\.000_-\;_-\[$₱-3409\]* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl90
	{mso-number-format:"_-\[$₱-3409\]* \#\,\#\#0\.000_-\;\\-\[$₱-3409\]* \#\,\#\#0\.000_-\;_-\[$₱-3409\]* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl91
	{color:#E97132;
	mso-number-format:"_-\[$₱-3409\]* \#\,\#\#0\.000_-\;\\-\[$₱-3409\]* \#\,\#\#0\.000_-\;_-\[$₱-3409\]* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl92
	{mso-number-format:"_-* \#\,\#\#0\.00000000_-\;\\-* \#\,\#\#0\.00000000_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl93
	{mso-number-format:"_-* \#\,\#\#0\.00000000_-\;\\-* \#\,\#\#0\.00000000_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FBE2D5;
	mso-pattern:black none;}
.xl94
	{color:#E97132;
	mso-number-format:"_-* \#\,\#\#0\.00000000_-\;\\-* \#\,\#\#0\.00000000_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl95
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.00000000_-\;\\-* \#\,\#\#0\.00000000_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl96
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;
	white-space:normal;}
.xl97
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0_-\;\\-* \#\,\#\#0_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  |   |   | 5,465.174 |  
-- | -- | -- | -- | --
Transaction | USDT | KRW | SUM | PI/USDT
Date | $               31,818.85 | ₩        47,074,248.036 | ₱       24,847.549 | 1.28056276
02월 21일 | $             60.00000000 | ₩              88,800.000 | ₱             93.793 | 0.63970000
02월 24일 | $            271.27230000 | ₩             401,483.004 | ₱            178.270 | 1.52168654
02월 25일 | $         1,132.94790000 | ₩          1,676,762.892 | ₱            731.820 | 1.54812343
03월 03일 | $             16.75630000 | ₩              24,799.324 | ₱             10.057 | 1.66600000
03월 04일 | $            653.82590000 | ₩             967,662.332 | ₱            386.051 | 1.69362421
03월 07일 | $         6,723.11060000 | ₩          9,950,203.688 | ₱         3,632.703 | 1.85071820
03월 07일 | $        13,459.76220000 | ₩         19,920,448.056 | ₱         7,409.649 | 1.81651802
03월 11일 | $         1,334.44750000 | ₩          1,974,982.300 | ₱            961.875 | 1.38733873
03월 18일 | $         2,041.18620000 | ₩          3,020,955.576 | ₱         1,832.471 | 1.11389801
03월 26일 | $         1,690.68790000 | ₩          2,502,218.092 | ₱         1,946.280 | 0.86867657
03월 31일 | $            774.27890000 | ₩          1,145,932.772 | ₱         1,064.580 | 0.72730879
04월 06일 | $         3,660.57026538 | ₩          5,400,000.000 | ₱         6,600.000 | 0.55000000
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  



</body>

</html>



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{mso-number-format:"_-* \#\,\#\#0\.00_-\;\\-* \#\,\#\#0\.00_-\;_-* \0022-\0022_-\;_-\@_-";}
.xl64
	{mso-number-format:"_-* \#\,\#\#0\.00_-\;\\-* \#\,\#\#0\.00_-\;_-* \0022-\0022_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl65
	{mso-number-format:"_-* \#\,\#\#0\.00_-\;\\-* \#\,\#\#0\.00_-\;_-* \0022-\0022??_-\;_-\@_-";
	border:.5pt solid windowtext;}
.xl66
	{mso-number-format:"Short Date";
	text-align:center;
	border:.5pt solid windowtext;}
.xl67
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
.xl68
	{font-weight:700;
	mso-number-format:"_-* \#\,\#\#0\.00_-\;\\-* \#\,\#\#0\.00_-\;_-* \0022-\0022_-\;_-\@_-";
	text-align:center;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


일자 | 점수 | 등락
-- | -- | --
2025-04-08 | 11.38 | 0.05
2025-04-07 | 11.33 | 0.05
2025-04-06 | 11.28 | 0.05
2025-04-05 | 11.23 | 0.02
2025-04-04 | 11.21 | 0.05
2025-04-03 | 11.16 | 0.04
2025-04-02 | 11.12 | 0.06
2025-04-01 | 11.06 | 0.02
2025-03-31 | 11.04 | 0.06
2025-03-30 | 10.98 | 0.04
2025-03-29 | 10.94 | 0.04
2025-03-28 | 10.90 | 0.04
2025-03-27 | 10.86 | 0.03
2025-03-26 | 10.83 | 0.05
2025-03-25 | 10.78 | 0.05
2025-03-24 | 10.73 | 0.03
2025-03-23 | 10.70 | 0.05
2025-03-22 | 10.65 | 0.05
2025-03-21 | 10.60 | 0.05
2025-03-20 | 10.55 | 0.04
2025-03-19 | 10.51 | 0.04
2025-03-18 | 10.47 | 0.04
2025-03-17 | 10.43 | 0.05
2025-03-16 | 10.38 | 0.04
2025-03-15 | 10.34 | 0.05
2025-03-14 | 10.29 | 0.03
2025-03-13 | 10.26 | 0.05
2025-03-12 | 10.21 | 0.04
2025-03-11 | 10.17 | 0.04
2025-03-10 | 10.13 | 0.04
2025-03-09 | 10.09 | 0.04
2025-03-08 | 10.05 | 4.72
2025-03-07 | 5.33 | -
2025-03-06 | 5.33 | 5.33
2025-03-05 | - | -         9.93
2025-03-04 | 9.93 | 0.02
2025-03-03 | 9.91 | 0.04
2025-03-02 | 9.87 | 0.05
2025-03-01 | 9.82 | 0.05
2025-02-28 | 9.77 | 0.37
2025-02-27 | 9.40 | 9.40



</body>

</html>




<파이코인 자가진단 충성도 체크리스트>

|#|Check List|Point|
|--|--|--|
|1| 4년 째 채굴 중이다.                       |10/10|
|2| 노드 운영중이며 노드 보너스 +10점 나온다. |10/10|
|3| kyc 및 마이그레이션을 모두 완료했다.      |10/10|
|4| 3년 100% 락업을 신청했다.                 |10/10|
|5| 오픈메인넷 이후 수 천 코인 매입했다.      |10/10|
|6| 매입한 코인으로 3년 100% 온체안 락업했다. |10/10|
|7| 코어팀을 100% 신뢰하고 3년 이상 존버한다. |10/10|
|8| 하루에 수 십번 파이 뉴스와 가격동향을 체크한다.    |10/10|
|9| 가격이 많이 하락해도 화가 나거나 걱정되지 않는다.|10/10|
|10| 곧, 비트코인이나 이더리움과 어깨를 나란히 할거라 믿는다.|10/10|






<Debezium을 사용하여 SQL Server에 CDC 구성하기>
   - https://velog.io/@dambyul/Debezium%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-SQL-Server%EC%97%90-CDC-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0




<MS-SQL 날짜 계산>
/*
select DATEADD(YEAR,  -10, '2024-11-01')  as year_M10   -- 날짜계산 10년 전
     , DATEADD(YEAR,   10, '2024-11-01')  as year_P10   -- 날짜계산 10년 후
     , DATEADD(MONTH, -10, '2024-11-01')  as month_M10  -- 날짜계산 10개월 전
     , DATEADD(MONTH,  10, '2024-11-01')  as month_P10  -- 날짜계산 10개월 후
     , DATEADD(DAY,   -10, '2024-11-01')  as day_M10    -- 날짜계산 10일 전
     , DATEADD(DAY,    10, '2024-11-01')  as day_P10    -- 날짜계산 10일 후
     , DATEDIFF(YEAR, '1974-09-30', GETDATE())          -- 날짜계산 출생 이후 오늘 몇 년 지났는지?!
     , DATEDIFF(MONTH,'1974-09-30', GETDATE())          -- 날짜계산 출생 이후 오늘 몇 달 지났는지?!
     , DATEDIFF(DAY,  '1974-03-28', GETDATE())          -- 날짜계산 출생 이후 오늘 몇 일 지났는지?!
    ;
*/





<Welcome to the webcrawl wiki!>

* 데이터 스토리 다비 
    - https://www.youtube.com/@datastorydavi
* 데이터 스토리 다비 
    - https://datastorydavi.tistory.com/
* 클릭!클릭! 코딩없이 시작하는 엑셀 크롤링 
    - https://wikidocs.net/book/7776
* 엑셀 2010, 2013 버전 이용자를 위한 플러그인
    - https://www.microsoft.com/ko-kr/download/details.aspx?id=39379



1.롯데시네마 영화랭킹(Web)

    - 엑셀 파워쿼리를 이용하여 코딩없이 웹 페이지의 컨텐츠를 수집
    - 수집한 결과에 조건부 서식을 적용



2.다음 뉴스(Web)

    - 엑셀 파워쿼리를 이용하여 다양한 웹페이지 구성 요소 중 필요한 영역을 선택하여 코딩없이 웹 페이지의 컨텐츠를 수집
    - 웹페이지의 다양한 URL 형태 실습
    - 데이터 새로고침 방법 실습
    - 파워쿼리 편집기와 엑셀 이동 실습



3.구글 알리미(RSS)

    - 구글 알리미를 활용한 뉴스 수집 실습
    - RSS를 이해하고, XML문서의 구조를 이해
    - 복수의 키워드에 대한 결과를 하나의 결과물로 통합 관리
    - 단어 분리를 통해 컨텐츠 빈도 분석


4.네이버증권 주가정보(Web)

    - 여러 페이지로 구성된 곳의 페이지별 URL 구조 이해
    - 주어진 변수에 따라 페이지 수집을 처리할 함수 생성
    - 함수 반복 실행



5.아파트 실거래가(API)

    - 정부에서 제공하는 Data.go.kr의 데이터 활용
    - Web Page외에 API형태의 데이터 활용 방법 습득
    - API 요청값을 변경하여 다양한 데이터 수집


    - let
    -     startTable = #table({},{}),
    -     resultTotal = List.Accumulate({0..11}, startTable, (state, current) => Table.Combine({state, get_price(current)}))
    - 
    - in
    -     resultTotal




6.조달청 나라장터 입찰정보(Web, API)




7.네이버 쇼핑, 블로그 검색(API)

<블로그>

    - XML => https://openapi.naver.com/v1/search/blog.xml
    - JSON => https://openapi.naver.com/v1/search/blog.json


<쇼핑>

    - XML => https://openapi.naver.com/v1/search/shop.xml
    - JSON => https://openapi.naver.com/v1/search/shop.json




<네이버상품 : 노트북,  API호출>

- 메뉴 > 데이터 > 데이터 가져오기 > 기타 원본에서(O) > 빈쿼리(Q)

- 메뉴 > 홈 > 고급 편집기 : 아래의 내용 입력 ↓

let 
    url = "https://openapi.naver.com/v1/search/shop.json?query=노트북&display=100&sort=sim&start=1&exclude=used:rental:cbshop:중고:렌탈:해외직구:구매대행",
    headers = [#"Content-Type"="application/json", #"X-Naver-Client-Id"="VKfgK4lgJbyNXunp15Hq", #"X-Naver-Client-Secret"="0Mw2k2Zkpa"],
    response = Json.Document(Web.Contents(url, 
        [ 
            Headers = headers 
        ])),
    items = response[items],
    #"테이블로 변환됨" = Table.FromList(items, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
    #"확장된 Column1" = Table.ExpandRecordColumn(#"테이블로 변환됨", "Column1", {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}, {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}),
    items1 = #"확장된 Column1"{0}
in
    items1








-- 반복해서 수행하기
let
    startTable = #table({},{}),
    resultTotal = List.Accumulate({1..10}, startTable, (state, current) => Table.Combine({state, get_list(current)})),
    #"변경된 유형" = Table.TransformColumnTypes(resultTotal,{{"title", type text}, {"link", type text}, {"image", type text}, {"lprice", Int64.Type}, {"hprice", Int64.Type}, {"mallName", type text}, {"productId", type text}, {"productType", type text}, {"brand", type text}, {"maker", type text}, {"category1", type text}, {"category2", type text}, {"category3", type text}, {"category4", type text}})

in
    #"변경된 유형"






    - <상품정보 링크>
    - =HYPERLINK( , "[클릭]")    

    - <사진 링크>
    - =HYPERLINK( , "[사진링크]")




8.ChatGPT 기능 연결(API)



---------------------------------------------------------------------------------------------------------------------------------------------------


<네이버쇼핑API>

https://developers.naver.com/docs/serviceapi/search/shopping/shopping.md#%EC%87%BC%ED%95%91


---------------------------------------------------------
요청 URL                                      | 반환 형식
--------------------------------------------- | ---------
https://openapi.naver.com/v1/search/shop.xml  | XML
https://openapi.naver.com/v1/search/shop.json | JSON
---------------------------------------------------------





<상품 검색어 입력>
let
    원본 = (current) =>
    let 
        search_text = "갤럭시Z플립6 전색상 가능 특가재고",
        url = "https://openapi.naver.com/v1/search/shop.json?query="&search_text&"&display=100&originalQuerySearch=true&sort=sim&exclude=used:rental:cbshop:중고:렌탈:해외직구:구매대행&start="&Number.ToText((current-1)*100+1),
        headers = [#"Content-Type"="application/json", #"X-Naver-Client-Id"="VKfgK4lgJbyNXunp15Hq", #"X-Naver-Client-Secret"="0Mw2k2Zkpa"],
        response = Json.Document(Web.Contents(url, 
            [ 
                Headers = headers 
            ])),
        items = response[items],
        #"테이블로 변환됨" = Table.FromList(items, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
        #"확장된 Column1" = Table.ExpandRecordColumn(#"테이블로 변환됨", "Column1", {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}, {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}),
        #"변경된 유형" = Table.TransformColumnTypes(#"확장된 Column1",{{"title", type text}, {"link", type text}, {"image", type text}, {"lprice", Int64.Type}, {"hprice", Int64.Type}, {"mallName", type text}, {"productId", type text}, {"productType", type text}, {"brand", type text}, {"maker", type text}, {"category1", type text}, {"category2", type text}, {"category3", type text}, {"category4", type text}}),
        #"제거된 열 수" = Table.RemoveColumns(#"변경된 유형",{"hprice", "productId", "productType", "category3", "category4"})
    in
        #"제거된 열 수"
in
    원본




<상품500개 조회>
let
    startTable = #table({},{}),
    resultTotal = List.Accumulate({1..5}, startTable, (state, current) => Table.Combine({state, set_keyword(current)})),
    #"이름을 바꾼 열 수" = Table.RenameColumns(resultTotal,{{"상품명", "상품명"}, {"연결", "연결"}, {"사진", "사진"}, {"최저가", "최저가"}, {"판매몰", "판매몰"}, {"브랜드", "브랜드"}, {"메이커", "메이커"}})
in
    #"이름을 바꾼 열 수"




-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------








<검색상품명입력>
--
let
    원본 = (current) =>
    let 
        search_text = "신일 중포장 박스테이프 80m 투명 테이프 OPP테이프 40개",
        url = "https://openapi.naver.com/v1/search/shop.json?query="&search_text&"&display=100&originalQuerySearch=true&sort=sim&exclude=used:rental:cbshop:중고:렌탈:해외직구:구매대행&start="&Number.ToText((current-1)*100+1),
        headers = [#"Content-Type"="application/json", #"X-Naver-Client-Id"="VKfgK4lgJbyNXunp15Hq", #"X-Naver-Client-Secret"="0Mw2k2Zkpa"],
        response = Json.Document(Web.Contents(url, 
            [ 
                Headers = headers 
            ])),
        items = response[items],
        #"테이블로 변환됨" = Table.FromList(items, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
        #"확장된 Column1" = Table.ExpandRecordColumn(#"테이블로 변환됨", "Column1", {"title", "link", "image", "lprice", "mallName", "brand", "maker"}, {"title", "link", "image", "lprice", "mallName", "brand", "maker"}),
        #"변경된 유형" = Table.TransformColumnTypes(#"확장된 Column1",{{"title", type text}, {"link", type text}, {"image", type text}, {"lprice", Int64.Type}, {"mallName", type text}, {"brand", type text}, {"maker", type text}}),
        #"이름을 바꾼 열 수" = Table.RenameColumns(#"변경된 유형",{{"title", "상품명"}, {"link", "연결"}, {"image", "사진"}, {"lprice", "최저가"}, {"mallName", "판매몰"}, {"brand", "브랜드"}, {"maker", "메이커"}}),
        #"바꾼 값" = Table.ReplaceValue(#"이름을 바꾼 열 수","<b>","",Replacer.ReplaceText,{"상품명"}),
        #"바꾼 값1" = Table.ReplaceValue(#"바꾼 값","</b>","",Replacer.ReplaceText,{"상품명"})
    in
        #"바꾼 값1"      
in
    원본




<상품반복조회>
--
let
    startTable = #table({},{}),
    resultTotal = List.Accumulate({1..3}, startTable, (state, current) => Table.Combine({state, 검색상품명입력(current)}))
in
    resultTotal








-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------


<검색링크확인하기>

   - A2:신일 중포장 박스테이프 80m 투명 테이프 OPP테이프 40개
   - B2:=IF(A3="","",CONCAT("https://search.shopping.naver.com/search/all?adQuery=",A3,"&fo=true&origQuery=",A3,"&pagingIndex=1&pagingSize=40&productSet=total&query=",A3,""))
   - C2:" "
   - D2:=HYPERLINK(B3,B3)

-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------

