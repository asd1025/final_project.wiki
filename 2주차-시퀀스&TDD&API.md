# 시퀀스다이어그램
---

### 1. 회원가입


![회원가입](https://github.com/asd1025/final_project/blob/master/docs/diagram/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_sq.PNG)

 시나리오


```
사용자 : 비회원 고객
설명 : 비회원 고객이 회원가입 하는 시퀀스
사전 조건 : 회원이 아닌 고객
흐름
 1. 회원가입을 요청한다(고객)
 2. 회원 약관 페이지를 보여준다(시스템)
 3. 회원 약관에 동의/비동의를 체크한다
  3-1. 회원 약관에 동의하지 않는다면, 회원가입할 수 없다는 알람을 띄운다(시스템)
 4. 회원가입페이지를 보여준다(시스템)
 5. 회원정보를 입력한다 (아이디, 비밀번호, 주소, 전화번호, 이메일)  
    아이디 중복체크를 한다(고객)
 6. 아이디 중복 여부를 확인한다(시스템)
 7. 아이디 가능여부를 알려준다(시스템)
  8. 아이디 중복시 재시도 하게 한다(클라이언트)
 9. 가입하기 버튼을 누른다(고객)
 10. 기입 정보를 체크한다.(클라이언트)
    (아이디 중복체크를 안했거나, 필수기입에 미기입했다면 해당 부분에 포커스를 준다)
 11. 회원 정보를 저장한다 (시스템)
 12. 회원가입 완료 페이지를 보여준다(시스템)
```


---

![로그인](https://github.com/asd1025/final_project/blob/master/docs/diagram/%EB%A1%9C%EA%B7%B8%EC%9D%B8_sq.PNG)


![장바구니](https://github.com/asd1025/final_project/blob/master/docs/diagram/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88_sq.PNG)

![구매하기](https://github.com/asd1025/final_project/blob/master/docs/diagram/%EA%B5%AC%EB%A7%A4_sq.PNG)