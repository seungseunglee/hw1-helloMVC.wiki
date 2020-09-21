# 과제1. Servlet 웹 애플리케이션
주어진 hw1-helloMVC 프로젝트에 회원가입 기능 추가하기

## 작동 설명
1. **[index.jsp]** 첫 화면인 index.jsp에서 'go to register'를 클릭하면 Home 서블릿을 통해 /view/registerForm.jsp으로 이동한다.
2. **[registerForm.jsp]** 회원가입 화면인 registerForm.jsp에서 form 태그를 통해 회원 정보를 입력한다. 'register' 버튼을 누르면 form 태그의 action 설정에 의해 DoRegister 서블릿을 통해 처리된다.
3. **[DoRegister.java]** DoRegister는 registerForm.jsp에서 사용자로부터 받은 값으로 Customer 객체를 생성하고, CustomerService를 이용해 객체를 저장한다. 이때 setAttribute를 통해 customer 값을 저장하여 registerSuccess.jsp로 포워딩한다.
4. **[registerSuccess.jsp]** 회원가입이 성공적으로 완료되었음을 회원 정보와 함께 띄운다.