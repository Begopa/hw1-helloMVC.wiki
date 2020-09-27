## hw1-helloMVC의 목표
>1. registerForm.jsp 작성
>2. registerSuccess.jsp 작성
>3. DoRegister.java 작성


***

### 1. registerForm.jsp 작성
아이디, 비밀번호, 이름, 성별, 이메일을 입력하여 회원가입을 할 수 있는 양식을 작성하였습니다.

    <tr>
	<td>아이디</td>
	<td><input type="text" name="id" /></td>
    </tr>
    
    ...

    <tr>
        <td></td>
        <td><input type="submit" value="register" /></td>
    </tr>

위 코드와 같은 방식으로 양식 내용를 작성, 각각 name = " * "에 사용자가 입력된 내용이 저장되도록 하고 마지막에 register 버튼을 만들어 입력된 내용을 DoRegister.java로 전달하게 하였다.

### 2. registerSuccess.jsp 작성
회원가입 완료시 회원가입이 정상적으로 처리되었다는 문구와 함께 사용자가 자신이 입력한 내용을 확인 할 수 있도록 내용을 출력하고 메인 페이지로 돌아갈 수 있는 링크를 하단에 두었습니다.

    <ul>
	<li> Id: ${customer.id} </li>
	<li> Password: ${customer.password} </li>
	<li> gender: ${customer.gender} </li>
	<li> Name: ${customer.name} </li>
	<li> Email: ${customer.email} </li>
    </ul>

회원가입을 시도하여 DoRegister.java를 통해 customer에 사용자가 입력한 정보가 저장되는데, 이정보를 위와 같은 코드로 하나씩 출력합니다.

    <p>
        <a href="/hw1-helloMVC/index.jsp"> go to home page </a>
    </p>

이후 위 코드로 다시 메인 화면으로 돌아갈 수 있도록 링크를 만들어둡니다.

### 3.DoRegister.java 작성
CustomerService.java의 코드를 살펴보면

    private static final CustomerService instance = new CustomerService();

위 코드로 CustomerServic는 싱글톤으로서 스레드를 공유한다는 것을 알 수 있습니다. DoRegister.java에서는 스레드를 공유하며 이곳의 인스턴스에 고객정보를 저장합니다.
registerForm의 register 버튼을 통해 사용자가 입력된 정보가 DoRegister.java로 넘어오게 되면

    String id = request.getParameter("id");
    String password = request.getParameter("password");
    String name = request.getParameter("name");
    String gender = request.getParameter("gender");
    String email = request.getParameter("email");

위 코드와 같이 getParameter 메소드를 이용해 고객정보들을 받아오고 각 변수에 저장합니다.
그 이후,

    Customer customer = new Customer(id, password, name, gender, email);
    CustomerService service = (CustomerService) CustomerService.getInstance();
    service.addCustomer(customer);

이 코드로 getParamter로 받아온 정보를 저장한 변수로 Customer 객체를 만들고 getInstance();로 Customerservice 객체를 하나 생성합니다. 그리고 addCustomer로 Customer객체에 저장되었던 정보들을 인스턴스에 추가합니다. 

    page ="/view/registerSuccess.jsp";
    request.setAttribute("customer", customer);
    RequestDispatcher dispatcher = request.getRequestDispatcher(page);
    dispatcher.forward(request, response);

인스터스에 추가한 뒤 registerSuccess.jsp로 이동하여 회원가입이 성공적으로 이루어졌다는 문장과 함께 사용자가 입력한 정보를 확인할 수 있도록 합니다.

>메인화면으로 돌아오면 방금 전 입력한 정보로 로그인을 시도하여 잘 작동을 하는 것을 확인할 수 있습니다. 


