오픈메인넷 상장 후 지금까지 궁금한 점 6가지!

1. why? 3월 14일이 아닌, 2월 20일에 메인넷 오픈을 했을까?     - 파이데이에 맞춰서 ".pi 도메인"을 구매할 수 있도록 총알을 마련할 시간을 주었다?

2. why? 파이 역사상 가장 중요한 "파이데이"에 ".pi 도메인" 발표만 했을까?

코어팀은 ".pi 도메인" 가장 중요하게 생각한다?
3. why? 상장빔이 없었을까?

많은 사람들이 ".pi 도메인" 경매참여를 위해서 누눈가 가격을 누르고 있다?
4. who? 가격을 누르고 있는가?

거래소가 임의로 누르고 있는 줄 알았는데, 코어팀이 누르고 있다?
5. why? ".pi 도메인" 경매를 6월 28일까지 길게 진행할까?     - 파이2데이까지 가격을 누를 계획이다?

6. really? 6월 28일 전후로 범핑이 있을까?     - 파이2데이에는 진심 대박 호재를 터뜨릴 계획이 있다?

모든 의심은 ".pi 도메인" 으로 쏠리는 나의 의심증!

정답이 아니라서, 궁금해서 미치겠다!^^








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

