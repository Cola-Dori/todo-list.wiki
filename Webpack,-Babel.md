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

사용한 로더: 
- `sass-loader`
- `css-loader`
- `file-loader`
- `babel-loader`

```sh
$ npm i -D sass-loader css-loader file-loader babel-loader
```

<br />

### 플러그인
번들링된 결과물을 처리한다. 

사용한 플러그인
- `mini-css-extract-plugin`: 자바스크립트와 함께 번들링된 css파일을(자바스크립트 코드 내에 있는 css) 추출하여, css만 존재하는 파일을 만든다.

<br />

## 기타 옵션

### 웹팩 데브 서버
패키지: `webpack-dev-server`

빌드 대상이 되는 파일이 변경되었을 때, 웹팩 명령어를 재실행하지 않아도, 저장만 하면 웹팩으로 빌드한 뒤 브라우저를 새로고침해주는 기능. 다만 웹팩 데브 서버로 빌드한 결과물은 실제 파일로 생성되는게 아닌 메모리로 저장된 뒤, 루트 경로에 마운트된 실제 파일인 것 처럼 제공된다. 개발이 완료되고 나서는 웹팩 명령어를 재사용하여 결과물을 파일로 생성해야한다.

- `static.directory`: 정적 파일을 제공할 경로.
- `devMiddleware.publicPath`: 웹 페이지가 번들 파일을 루트 경로가 아닌 다른 경로에서 찾도록 설정하고 싶을 때 이 옵션을 사용하면 된다.
- `hot`: 모듈을 새로고침할 필요 없이 런타임에 업데이트 할 수 있다. 
  - 새로고침 시 상태가 초기화되는데, `hot`을 사용하면 변경 사항도 반영하고 상태는 유지
  - 변경된 부분만 업데이트 (브라우저의 devtool에서 변경하는 것과 유사함)

```js
module.exports = {
  ...
  devServer: {
    devMiddleware: { publicPath: "/dist" },
    static: {
      directory: path.join(__dirname)
    },
    hot: true
  },
  ...
}
```

<br />