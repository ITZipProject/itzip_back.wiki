### 1.테스트 코드 사용 이유 
우리 프로젝트는 여러 기능을 해당 프로젝트 기능에 적용할 예정이고 이에 따라 소프트웨어 회귀(Software regression)가 발생할 확률이 굉장히 높다고 판단하여 테스트 코드를 팀원들과 합의하에 적용하기로 결정하였습니다. 

아래는 회귀 그래프입니다.<br>
![image](https://github.com/user-attachments/assets/3905edf9-7d2c-4318-bac3-d3ba539be9c0)

### 2. 테스트의 종류 

1. 인수 테스트(Acceptance Test) : 인수하는 과정에 이뤄지는 테스트/ 배치된 시스템을 대상으로 검증한다.

```
장점:
1) 전체 시스템 이상 여부 신뢰도가 높은

단점:
1) 높은 비용 발생 (작성 비용 / 관리 비용/ 실행 비용)
```

2. 단위 테스트 (Unit Test) : 시스템의 일부인 하위 시스템을 대상으로 검증

```
장점:
1) 낮은 비용 (작성 비용 / 관리 비용 / 실행 비용)
2) 프로그래머 입장에서 높은 피드백 품질

단점:
1) 전체 시스템 이상 여부 신뢰도가 낮음 
```

3. 통합 테스트(Integration Test): 단위 모듈을 연결하여 집합된 협력 관계를 검증

```
점진적 상, 하양식 방법으로 모듈 결합 간 문제 여부를 테스트한다.
```

우리 서비스는 단위 테스트와 통합 테스트를 병행하여 진행할 예정입니다.
이유는 단위 테스트 만으로는 각각의 기능을 검증할 뿐 실제 사용자 경험을 테스트하기는 어렵다고 판단하여 통합 테스트도 진행할 것이며, 이때, 통합 테스트를 통해 매끄러운 연결 관계를 테스트 할 예정입니다. 이러한 부분이 검증할 필요가 없다면 과감히 테스트 코드를 제외하는 방식으로 할 예정입니다. 
 
### given/when/then 패턴

given-when-then 

- given(준비) : 어떠한 데이터가 준비되었을 때
- when(실행) : 어떠한 함수를 실행하면 
- then(검증) : 어떠한 결과가 나와야 한다.

RepositoryTest - 레포지토리 테스트는 기본적으로 JPA가 제공해주는 부분은 제외하고 진행할 예정입니다.

@DataJpaTest를 사용할 경우 아래와 같은 기능을 수행합니다.
- JPA 관련된 설정만 로드합니다. (WebMvc, Bean기능은 로드 되지 않습니다.)
- JPA를 사용해서 생성/조회/수정/삭제 기능의 테스트가 가능합니다.
- @Transactional을 기본적으로 내장하고 있으므로, 매 테스트 코드가 종료되면 자동으로 DB가 롤백된다.
- 기본적으로 내장 DB를 사용하는데, 설정을 통해 실제 DB로 테스트도 가능합니다.  (권장하지 않는 방법이다.) 이에 대한 내용은 공식홈페이지에서도 확인할 수 있습니다. 
- @Entity가 선언된 클래스를 스캔하여 저장소를 구성합니다. 

이러한 이유로 실제 DB를 통해 테스트하는 것이 아닌 테스트 DB를 따로 만들어 실제 사용하는 DB와 같은 환경에서 테스트 디비를 돌리기로 결정하였습니다. 

```
@DataJpaTest // @DataJpaTest annotation을 제공하는데 , 이것을 통해 repository 단위 테스트가 가능합니다. 
class UserRepositoryTest {

 // 테스트 할 레포지토리는 빈으로 등록되므로, @Autowired를 통해 의존성을 주입 받습니다. 
 @Autowired
 private UserRepository userRepository;


 @Test
 @DisplayName("사용자 추가")
 void addUser() {
   //given
   User user = new User(
            "itzip",
            "itzip1234",
            "itzip@naver.com",
            Role.USER);
   // when
   User saveUser = userRepository.save(user);

  // then
  assertThat(saveUser.getUsername()).isEqualTo(user.getUsername());
 }
}
```

### Service Test
1. Service 테스트와 다른 의존 관계에 결합을 끊어야함.
2. Service Test는 Web에대한 의존성을 주입 받으면 안됨 
@SpringBootTest와 같은 테스트를 사용하면 Service만 테스트하기 엄청 어려워짐 왜냐하면 모든 부분에 대한 주입이 들어오기때문이다.
ServiceTest는 Service안의 순수 자바 코드를 검증한다. 이게 만약 검증할 부분이 없다면 진지하게 CRUD만 이루어지는 것이기에 테스트를 짜야하는지 고민해보자. 

Mockito는 특정 객체를 가짜로 대체할 Mocking을 제공하고 있고, @Mock, @MockBean, @Spy , @SpyBean 

의존성 연결 느슨하게 만들기 

- ServiceTest에는 Mockito를 사용 (@ExtendWith)
- @Mock으로 선언한 객체는 의존하고 있는 실제 객체 대신에 @Mock으로 선언한 객체로 바꿔치기 된다.
- Service내에 의존하는 Repository를 @Mock으로 선언하면 Repository Bean에 의존하지 않고 테스트가 가능해진다.
- Service 클래스를 @InjectMocks로 선언함으로써, @Mock으로 선언된 가짜 객체들을 의존한 Service 객체가 생성됨

```
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
   @Mock
   private UserRepository userRepository;

   @InjectMocks
   private UserService userService;

   @Spy
   private JwtUtil jwtUtil;

   @Spy // spy는 실제 객체를 주입해준다. 메서드들도 실제로 존재함.
   private BcryptPasswordEncoder psswordEncoder;


    @Test
    @DisplayName("회원가입")
    void signup() {
        //given 입력값 리턴값
        SignupRequest request = SignupRequest.builder()
                .username("itzip")
                .password("itzip1234")
                .email("itzip@naver.com")
                .build();

        when(userRepository.findByUsername(any(String.class)))
                .thenReturn(Optional.empty());
        //when
        ResponseStatusDto response = userService.signup(request);
        
        //then
        assertThat(response.getStatusCode()).isEqualTo(StatusEnum.SIGNUP_SUCCESS.getStatusCode());
        assertThat(response.getMsg()).isEqualTo(StatusEnum.SIGNUP_SUCCESS.getMsg()); // 여기서는 필드값을 비교해도 됩니다. 꼭 이런식으로 안해도됨. 

        verify(userRepository, times(1)).save(any(User.class));
    }
}
```

- @ExtendWith(MockitoExtension.class) 테스트 클래스가 Mockito를 사용함을 의미한다.
- @Mock: 실제 구현된 객체 대신에 Mock 객체를 사용하게 될 클래스를 의미합니다. 테스트 런타임 시 해당 객체 대신 Mock 객체가 주입되어 Unit Test가 처리됩니다.
- @InjectMocks: Mock 객체가 주입된 클래스를 사용하게 될 클래스를 의미합니다. 테스트 런타임 시 클래스 내부에 선언된 멤버 변수들 중에서 @Mock으로 등록된 클래스의 변수에 실제 객체 대신 Mock객체가 주입되어 UnitTest진행된다. 


##### 컨트롤러 테스트는 작성할 지에 대한 논의 후 작성 예정 * - 예전에는 안하기로 했었음. 