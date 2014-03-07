```sql
-- 코디등록
INSERT INTO codyset(tid,bid,csname) VALUES (".get["tId"].",".get["bId"].",'".get["csName"]."');
-- 옷장 생성
INSERT INTO closet(cname) VALUES('".get["cName"]."');
-- 옷장 수정
UPDATE closet WHERE cname=".get["cName"].";
-- 옷장 제거
DELETE FROM closet WHERE cid=".get["cId"].";
DELETE FROM ccgrp WHERE cid=".get["cId"].";
-- 코디 이름 수정
UPDATE codyset SET csname=".get["csName"]";
-- 코디 제거
DELETE FROM codyset WHERE csid=".get["csId"].";
DELETE FROM ccgrp WHERE csid=".get["csId"].";
```