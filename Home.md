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
    원본 = (current) =>
    let
        url = "https://openapi.naver.com/v1/search/shop.json?query=노트북&display=100&sort=sim&start="&Number.ToText((100*(current-1))+1),
        headers = [#"Content-Type"="application/json", #"X-Naver-Client-Id"="VKfgK4lgJbyNXunp15Hq", #"X-Naver-Client-Secret"="0Mw2k2Zkpa"],
        response = Json.Document(Web.Contents(url,
            [
                Headers = headers
            ])),
        items = response[items],
        #"테이블로 변환됨" = Table.FromList(items, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
        #"확장된 Column1" = Table.ExpandRecordColumn(#"테이블로 변환됨", "Column1", {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}, {"title", "link", "image", "lprice", "hprice", "mallName", "productId", "productType", "brand", "maker", "category1", "category2", "category3", "category4"}),
        #"변경된 유형" = Table.TransformColumnTypes(#"확장된 Column1",{{"lprice", Int64.Type}})
    in    
        #"변경된 유형"  
in
    원본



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



-- 에누리닷컴 상품조회 --

-- let
--     원본 = Web.BrowserContents("https://www.enuri.com/list.jsp?cate=0404&from=search&keyword=%EB%85%B8%ED%8A%B8%EB%B6%81&skeyword=%EB%85%B8%ED%8A%B8%EB%B6%81&page=1"),
--     #"HTML에서 추출된 테이블" = Html.Table(원본, {{"Column1", ".tag\-\-rank"}, {"Column2", ".tag\-\-rank + *"}, {"Column3", ".item__attr"}, {"Column4", ".item__summ"}, {"Column5", ".item__etc\-\-date"}, {"Column6", ".container B:nth-child(1)"}, {"Column7", "B:nth-child(1) + EM + *"}, {"Column8", ".option__row:nth-child(1) .tx\-\-condition"}, {"Column9", ".option__row:nth-child(1) .opt\-\-price"}, {"Column10", ".option__row:nth-child(1) .tx\-\-price"}, {"Column11", ".option__row:nth-child(1) .opt\-\-count"}, {"Column12", ".item__btn\-\-view"}, {"Column13", ".item__btn\-\-subscritbe"}, {"Column14", ".option__row:nth-child(1) LABEL"}, {"Column15", ".option__row:nth-child(1) .btn\-\-opt-compare"}, {"Column16", ".item__attr EM:nth-child(5) + *"}, {"Column17", ".ico-etc-star + *"}, {"Column18", ".option__row:nth-child(2) .tx\-\-condition"}, {"Column19", ".option__row:nth-child(2) .opt\-\-price"}, {"Column20", ".option__row:nth-child(2) .tx\-\-price"}, {"Column21", ".option__row:nth-child(2) .opt\-\-count"}, {"Column22", ".option__row:nth-child(2) LABEL"}, {"Column23", ".option__row:nth-child(2) .btn\-\-opt-compare"}, {"Column24", ".item__attr EM:nth-child(6) + *"}, {"Column25", ".option__row:nth-child(3) .tx\-\-condition"}, {"Column26", ".option__row:nth-child(3) .opt\-\-price"}, {"Column27", ".option__row:nth-child(3) .tx\-\-price"}, {"Column28", ".tx-btn-opt *"}, {"Column29", ".btn\-\-opt-fold *"}, {"Column30", ".tag\-\-today-depart"}, {"Column31", ".tag\-\-today-depart *"}, {"Column32", ".item__attr .tx_highlight"}, {"Column33", ".tag\-\-price__text"}, {"Column34", ".tag\-\-price__text *"}, {"Column35", ".tooltip"}, {"Column36", ".tooltip *"}, {"Column37", ".item__cont + .item__cont DT"}, {"Column38", ".item__btn\-\-movie"}, {"Column39", ".is\-\-hide .tx\-\-rank + *"}, {"Column40", ".is\-\-hide .tx\-\-rank"}, {"Column41", ".item__tx\-\-copy"}, {"Column42", ".wow_area EM"}, {"Column43", ".wow_area DT"}, {"Column44", ".btn\-\-dic.tx\-\-condition"}, {"Column45", ".item__tx\-\-copy *"}}, [RowSelector=".prodItem"]),
--     #"변경된 유형" = Table.TransformColumnTypes(#"HTML에서 추출된 테이블",{{"Column1", Int64.Type}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", Int64.Type}, {"Column11", type text}, {"Column12", type text}, {"Column13", type text}, {"Column14", type text}, {"Column15", type text}, {"Column16", type text}, {"Column17", type text}, {"Column18", type text}, {"Column19", type text}, {"Column20", Int64.Type}, {"Column21", type text}, {"Column22", type text}, {"Column23", type text}, {"Column24", type text}, {"Column25", type text}, {"Column26", type text}, {"Column27", Int64.Type}, {"Column28", type text}, {"Column29", type text}, {"Column30", type text}, {"Column31", type text}, {"Column32", type text}, {"Column33", Percentage.Type}, {"Column34", Int64.Type}, {"Column35", type text}, {"Column36", type text}, {"Column37", type text}, {"Column38", type text}, {"Column39", type text}, {"Column40", type text}, {"Column41", type text}, {"Column42", type text}, {"Column43", type text}, {"Column44", type text}, {"Column45", type text}})
-- in
--     #"변경된 유형"