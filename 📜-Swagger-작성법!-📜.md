# 응답 및 예외 처리 방식

## 1. 응답(200) 작성 방식

- `@ResponseCodeAnnotation`를 사용한다.
- `@ResponseCodeAnnotation(CommonResponseCode.코드이름)`를 컨트롤러에 어노테이션으로 넣으면 된다.
- @ResponseCodeAnnotation 어노테이션을 사용하지 않는다면 자동으로 200으로 처리된다.

    ![Response Code Annotation Example](https://github.com/user-attachments/assets/452db680-deca-4ea3-80ed-c8ab7ef9e050)

    위 사진과 같이 `CREATED`는 `CREATED`라고 어노테이션을 사용해서 Swagger에 알려주는 모습.

## 2. 예외(4XX, 5XX) 작성 방식

- `@ExceptionCodeAnnotations`를 사용한다.
- `@ExceptionCodeAnnotations({CommonExceptionCode.코드이름, CommonExceptionCode.코드이름})`
- 응답 방식과 다르게 `{}`를 사용해서 배열 형태로 넘겨준다. 이유는 여러 예외가 발생할 수 있다고 알려줘야 하기 때문.
- 예외가 1개여도 {}안에 넣어야 한다.

    ![Exception Code Annotation Example](https://github.com/user-attachments/assets/fce86caf-56ba-4f69-a49c-68f2c6ed2bc6)

    위 사진은 `BAD_GATEWAY`, `BAD_REQUEST`를 반환하는 모습. 어노테이션을 사용하지 않는다면 스웨거에는 예외가 적히지 않는다.

## 3. 추가

- @ApiResponses, @ApiResponse 를 사용 할 수는 있으나 자동으로 응답 형식, 예외 형식을 맞춰주지 않음 사용하지 않는 게 좋다. 아니 사용하지 말자
- 좀 더 사용을 편리하게, 구속되지 않고 사용할 수 있도록 만들라고 했으나 실력 부족으로 인해 오히려 제약이 생겨버린 모순.
  - **결론**: 봐주세요.