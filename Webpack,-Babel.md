## 개요
웹팩과 바벨 설정 관련하여 공부한 내용을 정리함

<br />

## Webpack
### 기본 패키지: `webpack`, `webpack cli`
```sh
$ npm i -D webpack webpack cli
```
웹팩을 사용하기 위한 기본적인 패키지로, 반드시 설치해야한다.

<br />

### 로더
웹팩을 사용할 때 자바스크립트 파일이 아닌 웹 리소스(HTML, CSS, Images, Font)를 변환할 수 있도록 도와주는 모듈(패키지).
TypeScript -> JavaScript로의 변환을 제공하는 로더나, JavaScript에 Babel을 적용하는 로더도 존재한다.

플러그인은 번들된 파일을 대상으로 적용되지만, 로더는 번들링 하기 전의 개별 파일마다 적용된다.

웹팩 설정파일의 `module`에 `rules`로 추가. `test`에는 적용할 파일, `use`에는 적용할 로더를 배열에 담아서 작성(로더가 여러개라면 배열의 뒤에서 앞방향으로 로더가 순차적으로 적용되므로 순서에 따라 결과가 달라진다.)

사용한 로더
- `sass-loader`
- `css-loader`
- `file-loader`
- `babel-loader`

<br />

### 플러그인
번들링된 결과물을 처리한다. 

사용한 플러그인
- `mini-css-extract-plugin`: 자바스크립트와 함께 번들링된 css파일을(자바스크립트 코드 내에 있는 css) 추출하여, css만 존재하는 파일을 만든다.

<br />

### 기타
- `webpack-dev-server`: 
<br />