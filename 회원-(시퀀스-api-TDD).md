
### 회원
- 아이디 중복 조회
- 회원가입 
- 로그인

![회원가입](https://github.com/asd1025/final_project/blob/master/docs/diagram/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_sq.PNG)

 ###### 시나리오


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
![로그인](https://github.com/asd1025/final_project/blob/master/docs/diagram/%EB%A1%9C%EA%B7%B8%EC%9D%B8_sq.PNG)

###### 시나리오


```
사용자 : 고객
설명 : 고객이 로그인 하는 경우
사전 조건 : 비로그인 상태
흐름
 1. 로그인 페이지를 요청한다(고객)
 2. 로그인 페이지를 보여준다(시스템)
 3. 로그인을 요청한다(고객)
 4. 유효성 검사를 한다(시스템)
 (보안적 측면 )
 5. 입력된 값을 가지고 로그인 요청을 한다(시스템)
 6. 회원 정보가 있다면, DB에서 받은 회원정보를 세션에 저장한다(시스템)
 6-1. 회원 정보가 없다면, 로그인 실패를 알려준다(시스템)
 7. 로그인 후, 메인페이지로 이동한다(시스템)
```






 ###### user api

![회원uri](https://github.com/asd1025/final_project/blob/master/docs/imgs/user_uri.PNG)




```java
/**
	 *  아이디 중복 체크
	 *  Get으로 받은 id의 중복체크
	 *  true : id 사용불가 (중복) / false : id 사용 가능
	 * **/
	@ApiOperation(value="아이디 중복 조회")
	@RequestMapping(value="/checkid/{id}",method=RequestMethod.GET)
	public JSONResult checkId(@PathVariable(value="id") String id) {
		System.out.println(id);
		
		return JSONResult.success(id);
	}
```





```java
@Test
	public void testCheckId() throws Exception {
	ResultActions resultActions = mockMvc 
        .perform(get("/api/user/checkid/{id}", "user1").contentType(MediaType.APPLICATION_JSON));
	resultActions.andExpect(status().isOk()).andDo(print()).
	andExpect(jsonPath("$.result",is("success")))
	.andExpect(jsonPath("$.data",is("user1")));
	}
```





```java
/**
	 * 회원 가입 
	 * POST 방식으로 회원 기본 정보를 받는다.
	 * Gender는 기본:MALE
	 * MembershipStatus는 기본:MEMBER
	 * 
	 * */
	@ApiOperation(value="회원 가입")
	@RequestMapping(value="/join",method=RequestMethod.POST)
	public JSONResult join(@RequestBody UserVo userVo) {
		userService.join(userVo);
		return JSONResult.success(userVo);
	}
```



```java
@Test
	public void testJoin() throws Exception {
		UserVo userVo=new UserVo();
		userVo.setId("user2");
		userVo.setPassword("1234");
		userVo.setName("김가나");
		userVo.setPhone("010-9999-4444");
		userVo.setEmail("asd@naver.com");
		userVo.setBirth("920101");
		
		ResultActions resultActions = mockMvc 
				.perform(post("/api/user/join")
				.contentType(MediaType.APPLICATION_JSON)
				.content(new Gson().toJson(userVo)));
					
		resultActions.andExpect(status().isOk()).andDo(print()).
		andExpect(jsonPath("$.result",is("success")));
	}
```





```java
/**
	 * 로그인 check
	 * POST로 받은 ID, PASSWORD로 로그인 체크를 하여,
	 * 존재한다면 해당 UserVo 객체를, 없다면 null 을 반환한
	 * 로그인 성공시 authUser session에 저장한다
	 **/
	@ApiOperation(value="로그인")
	@RequestMapping(value="/login",method=RequestMethod.POST)
	public JSONResult login(@RequestBody UserVo userVo,HttpSession session) {
		UserVo authUser = userService.login(userVo);
		if(authUser!=null) {
			session.setAttribute("authUser", authUser);
			return JSONResult.success(userVo);
		}
		return JSONResult.fail("loginfail");
	}
```



```java
@Test
	public void testLogin() throws Exception {
		UserVo userVo=new UserVo();
		userVo.setId("user2");
		userVo.setPassword("1234");
		ResultActions resultActions = mockMvc 
		.perform(post("/api/user/login")
		.contentType(MediaType.APPLICATION_JSON)
		.content(new Gson().toJson(userVo)));
		
		resultActions.andExpect(status().isOk()).andDo(print()).
		andExpect(jsonPath("$.result",is("success")));
	}
```


