`@RestController`   
    - 뷰를 렌더링하지 않고, 결과를 직접 응답 본문에 쓴다.

`@GetMapping`  
    - @RequestMapping(method=RequestMethod.GET)에 대한 스프링의 축약형 어노테이션

`@RequestParam(required=flase, defaultValue="")`  
    - Http쿼리(?name=Minho)를 통해 요청할 수 있다.