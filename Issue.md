### CRUD 예상 SQL문
```sql
-- 코디등록
INSERT INTO codyset(tid,bid,csname) VALUES (".get["tId"].",".get["bId"].",'".get["csName"]."');
-- 옷장 생성
INSERT INTO closet(cname) VALUES('".get["cName"]."');
-- 옷장 수정
UPDATE closet WHERE cname=".get["cName"].";
-- 옷장 제거 : 옷장이 제거 되면 옷장과 함께 해당 옷장에 연결된 코디리스트가 제거되야함
DELETE FROM closet WHERE cid=".get["cId"].";
DELETE FROM ccgrp WHERE cid=".get["cId"].";
-- 코디 이름 수정
UPDATE codyset SET csname=".get["csName"]";
-- 코디 제거 : 코디가 제거 되면 코디와 함께 코디가 등록된 코디리스트가 제거되어야함
DELETE FROM codyset WHERE csid=".get["csId"].";
DELETE FROM ccgrp WHERE csid=".get["csId"].";
```

### 상세보기html에서 뒤로가기 눌렀을때 기존 정보유지 하기