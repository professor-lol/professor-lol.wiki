# Code Convention

## Request Body
- 기본 생성자 생성하기
> 기본 생성자가 있어야 주입 가능.

## Response Body
- 기본 생성자 생성하기
> 보통 아무것도 필요X / 우리쪽에서 값 주입해서 넘기니까 -> 기본 생성자 그냥 생성하기

## query 
- setter 열기
> model attribute에서 인식을 못할 것

## Domain
- StringUtils.isEmpty() 사용하지 말기 : spring 의존성이 들어감