## 팀원 소개

### FE
**Cola: [Github Link](https://github.com/bcad1591)**  
**Dori: [Github Link](https://github.com/kimyouknow)**

<br />

## 브랜치 구조
```directory
.
└── team29
   ├── dev-FE
   │    ├── cola
   │    └── dori
   └── demo
```
- `team29`: rebase로 upstream과 동기화
- `dev-FE`: upstream의 `team29`로 PR을 보내기 위해 `cola`, `dori` 브랜치를 합침
- `cola`, `dori`: 기능 개발 후 리뷰와 회고 및 `dev-FE`로 합침

<br />

## Commit Type

| 커밋 타입  | 설명                                          |
| ---------- | --------------------------------------------- |
| `Feat`     | 새로운 기능 추가                              |
| `Fix`      | 버그 수정                                     |
| `Docs`     | 문서 작업 수정                                |
| `Refactor` | 코드 리팩토링                                 |
| `Style`    | 코드 컨벤션 수정 (함수/변수명 변경 포함)      |
| `Test`     | 테스트 코드 작성                              |
| `Chore`    | 소스 코드를 건들지 않는 작업 (빌드 업무 수정) |
| `Design`   | 디자인 (스토리 보드) 작업                     |


<br />

## 커밋 컨벤션



<br />

## 이슈 템플릿 

```
## 목적
이슈를 생성한 목적

## 상세 내용
해당 이슈에 대한 상세한 정보(context)

## 참고사항
```

<br />

## Feature브랜치 이름 템플릿

```
feature-description-<#issue>
// 예시: feature-webpack-config#3
```

## pr 템플릿

```
Type: <description> <#issue number>
// 예시: Feat: webpack설정 #3
```

<br />

## 코드 리뷰 간격
- 기능 개발(혹은 더 짧은 간격)단위
- 가능한 한 많이 하기