# DB-Function


## 이름 마스킹
   - 이름 : 홍길동 -> 홍**, 규칙 : 첫글자 + (나머지 마스킹)
```
-- DROP FUNCTION [dbo].[FN_MASK_NM];
CREATE FUNCTION [dbo].[FN_MASK_NM]
(
  -- @STR 입력 파라메터
  @STR VARCHAR(50)
)
RETURNS VARCHAR(50)
AS
BEGIN
    DECLARE @RTNVALUE VARCHAR(50), @STRLEN INT;
	SET @STR = (REPLACE(@STR,' ' , ''));
    SET @STRLEN = LEN(@STR) - 1;
    SET @RTNVALUE = LEFT(@STR, 1) + REPLACE(SPACE(@STRLEN), ' ', '*');

	RETURN @RTNVALUE;
END;
```

## 이름 마스킹 사용법
```
SELECT temp_data.dbo.FN_MASK_NM('홍동') 
     , temp_data.dbo.FN_MASK_NM('홍길동') 
     , temp_data.dbo.FN_MASK_NM('홍길길동') 
     , temp_data.dbo.FN_MASK_NM('홍길길동동') 
     , temp_data.dbo.FN_MASK_NM('홍길길길동동동') 
     , temp_data.dbo.FN_MASK_NM('홍 길 동') 
     ;


## ID 마스킹
   - id : aabbccdd -> aa / 앞에 두 글자 노출, 나머지는 ****(4개)로 노출(자릿수를 알아볼수 없도록)
```
-- 5. ID 마스킹
-- DROP FUNCTION [dbo].[FN_MASK_ID];
CREATE FUNCTION [dbo].[FN_MASK_ID]
(
  -- @STR 입력 파라메터
  @STR VARCHAR(50)
)
RETURNS VARCHAR(50)
AS
 BEGIN
     DECLARE @RTNVALUE VARCHAR(50), @STRLEN INT;
     IF LEN(@STR) = 3
         BEGIN
             SET @RTNVALUE = LEFT(@STR, 2) + '*';
     END;
         ELSE
         IF LEN(@STR) >= 4
             BEGIN
                 SET @STRLEN = LEN(@STR) - 2;
                 SET @RTNVALUE = LEFT(@STR, 2) + REPLACE(SPACE(@STRLEN), ' ', '*')
         END;
             ELSE
             BEGIN
                 SET @RTNVALUE = @STR;
         END;
     RETURN @RTNVALUE;
 END;

SELECT [dbo].[FN_MASK_ID]('anakin12345')
     , [dbo].[FN_MASK_ID]('testid123234')
     , [dbo].[FN_MASK_ID]('341324sfgsg')
     , [dbo].[FN_MASK_ID]('fgfdsgdfg454545')
     , [dbo].[FN_MASK_ID]('hjhg2234')
     , [dbo].[FN_MASK_ID]('qweqwe12312')
     , [dbo].[FN_MASK_ID]('fhkfgj1333')
     ;

```

## 아이디 마스킹 사용법
```
SELECT [dbo].[FN_MASK_ID]('hong12345')
     , [dbo].[FN_MASK_ID]('testid123234')
     , [dbo].[FN_MASK_ID]('341324sfgsg')
     , [dbo].[FN_MASK_ID]('fgfdsgdfg454545')
     , [dbo].[FN_MASK_ID]('hjhg2234')
     , [dbo].[FN_MASK_ID]('qweqwe12312')
     , [dbo].[FN_MASK_ID]('fhkfgj1333')
     ;
```
