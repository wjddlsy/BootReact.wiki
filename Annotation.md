`@RestController`   
    - 뷰를 렌더링하지 않고, 결과를 직접 응답 본문에 쓴다.

`@GetMapping`  
    - @RequestMapping(method=RequestMethod.GET)에 대한 스프링의 축약형 어노테이션

`@RequestParam(required=flase, defaultValue="")`  
    - Http쿼리(?name=Minho)를 통해 요청할 수 있다.

`@Data`  
    - 접근자, 설정자, toString(), equals(), hashCode() 등 모든 필수 필드에 대한 생성자를 생성한다.

`@Document`  
    - 이 클래스를 몽고 DB 데이터 저장소에 저장하기에 적합한 것으로 지정한다.

`@Id`  
    - 몽고 도큐먼트의 기본 키라는 것을 나타낸다.

`@Configuration`  
    - 해당 클래스가 Bean의 소스라는 것을 표시한다.

`@Bean`  
    - init()의 리턴 값이 스프링 빈이라는 것을 나타낸다. (ex CommandLineRunner(스프링 부트의 유틸리티 클래스))

`@RestController`  
    - REST 컨트롤러라는 것을 나타낸다

`@Autowired`  
    - 생성자 주입은 Repository의 사본으로 자동으로 로드하는데 사용된다. 스프링에서 생성자 호출이 하나만 있는 경우에는 @Autowired 어노테이션을 포함할 필요가 없다.

`@Service`   
    - 서비스로 사용되는 스프링 빈이라는 것을 나타낸다. 스프링 부트는 이 클래스를 자옹으로 검사해 인스턴스를 생성한다.