추후에 API를 개발하면서 수정하게 될테니 간단하게 스웨거 설정을 알려드리겠습니다.

# Group definition

아래 코드와 같이 `GroupedOpenApi`를 스프링 빈으로 등록하게 되는데 그 이유는 스웨거 api 문서를 확인할 때 각 업무별로 그룹핑하여 나눠보기 하기 위함입니다.  
실제로 서버 실행해놓고 [여기](http://localhost:8080/swagger-ui/index.html) 클릭하면 알 수 있음. (로컬 기준)

SwaggerConfig.java

``` java
@Bean
public GroupedOpenApi allApi() {
    return GroupedOpenApi.builder()
            .group("all")
            .packagesToScan("com.pjt.core")
            .build();
}

@Bean
public GroupedOpenApi bookApi() {
    return GroupedOpenApi.builder()
            .group("book")
            .packagesToScan("com.pjt.core.example")
            .build();
}
```

> - group: 아래 이미지와 같이 selectbox에서 구분되는 명칭  
> - packagesToScan: 해당 패키지 하위에 있는 컨트롤러에 매핑되어 있는 api 가져옴.

그럼 스웨거에서 아래 이미지와 같은 모습을 확인할 수 있습니다.

![group](https://github.com/coincorezo/core-pjt-be/assets/89443479/60192304-43bd-4e8f-ac38-17d8591af6a2)

# 상세설정

![api-spec](https://github.com/coincorezo/core-pjt-be/assets/89443479/def6dc77-043b-48da-9879-43f1a86cc751)


스웨거를 추가하고 아무것도 설정하지 않아도 해당 api의 스펙을 확인할 수 있다.  
하지만 문제점이 하나 존재하는데... 해당 api를 보고 프론트 개발자는 해당 api가 어떤 기능을 하는지 어떤 객체를 보내고 어떤 객체를 받을지의 정보들이 부족하기 때문에 소스코드에 몇가지를 추가해줘야 된다.

## Controller class에 `@Tag` 추가

![tag](https://github.com/coincorezo/core-pjt-be/assets/89443479/c9b52b18-cca4-4931-b261-137ca0397e84)

`name`과 `description` 옵션을 지정할 경우 아래 이미지와 같다.

![tag-result](https://github.com/coincorezo/core-pjt-be/assets/89443479/f72a1e89-0dca-4b69-9f8f-c62e84c426b8)

## 각 api에 `@Operation` 추가

![operation](https://github.com/coincorezo/core-pjt-be/assets/89443479/78493564-e1dd-4377-b335-2973115ea8d1)

`summary`와 `description` 옵션을 지정할 경우 아래 이미지와 같다.

![operation-result](https://github.com/coincorezo/core-pjt-be/assets/89443479/1414222e-adcb-4442-9e3a-67eb2a6cd3cb)

## `@PathVariable`을 사용하는 경우 `@Parameter` 추가

![parameter](https://github.com/coincorezo/core-pjt-be/assets/89443479/7859e8b5-5efe-4e77-bd18-c3a6134ecd46)

`name`, `description`, `in` 옵션을 지정할 경우 아래 이미지와 같다.

![parameter-result](https://github.com/coincorezo/core-pjt-be/assets/89443479/8107b909-c3fd-47b3-82e0-fa1fb18301f4)

## request & response dto 필드에 `@Schema` 추가

![Schema](https://github.com/coincorezo/core-pjt-be/assets/89443479/96179cd3-31e6-4650-a9d6-7755c821caa9)

`description` 옵션을 지정할 경우 아래 이미지와 같다.

![image](https://github.com/coincorezo/core-pjt-be/assets/89443479/7656e157-434c-4f9c-b135-f50edb16ade1)

추가로 스웨거 환경설정 및 상세설정 변경이력이 필요하시다면 해당 링크 참고해주세요.
- [환경설정](https://github.com/coincorezo/core-pjt-be/commit/d40399d95a774181a16183ae1da5f12b143a4c90)
- [상세설정](https://github.com/coincorezo/core-pjt-be/commit/2302f89721b28c7bc22a309807d0fc8289eeedf0)

---

일단 여기까지 입니다. 궁금한거 생기면 [문서](https://springdoc.org/) 참고하세요. 물어보셔도 저도 몰라요 ㅎ
