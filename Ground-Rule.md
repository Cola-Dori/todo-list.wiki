## 팀원 소개

### FE
**Cola: [Github Link](https://github.com/bcad1591)**  
**Dori: [Github Link](https://github.com/kimyouknow)**

<br />

## 브랜치 구조
```directory

하나의 팀인 경우
.
└── team29
     ├── dev
     │    ├── cola
     │    └── dori
     └── demo


여러 팀인 경우
.
└── team29
     ├── dev
     │    ├── dev-FE 
     │    │    ├── cola
     │    │    └── dori
     │    └── dev-BE
     │         ├── ??
     │         └── ??
     └── demo

```
- `team29`: rebase로 `upstream/team29`와 동기화

- `dev`: `upstream/team29`로 PR을 보내기 위해 `cola`와 `dori` 브랜치를 병합 (현재 적용한 브랜치 룰)
  - `dev-**`: 여러 클래스에서 협업하는 경우, 각 팀마다 `dev`의 하위 브랜치 `dev-**`를 만들고,  
              그 하위 브랜치로 기능 개발 브랜치를 인원별로 생성한다.  
  - 각 팀별로 기능 개발이 완료되면 팀 단위로 `dev-**`로 병합 후, 최종적으로 `dev`로 병합하여 PR을 보낸다.

<br />

## Commit Convention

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

## 이슈 템플릿 
```issue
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