## 기존에 Prettier를 사용하지 않았던 이유

협업을 하는 과정에서 코드 컨벤션을 일치시키기 위해 ESLint를 도입했다. [eslint-config-airbnb](https://www.npmjs.com/package/eslint-config-airbnb)를 이용해 Airbnb Style Guide를 따르도록 했다. 

Prettier를 병행해서 사용하지 않더라도 ESLint 자체적으로 —fix 옵션을 주면 설정한 rule에 맞게 고쳐주는 기능을 제공한다. VSCode를 사용하는 경우 아래와 같이 `editor.codeActionsOnSave` 에 `source.fixAll.eslint` 을 `true`로 설정하면 저장 시점에 해당 파일에 대한 ESLint의 —fix 가 자동으로 실행된다.

```jsx
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true // ESLint에서 포맷팅을 하도록 활성화
  },
  "eslint.validate": ["javascript"],
  "[javascript]": {
    "editor.formatOnSave": false, // Prettier 확장도구로 인한 포맷팅은 비활성화
  },
}
```

VSCode를 사용하는 위더뷰 팀원들의 경우 위와 같은 부분에 대한 설정을 추가하거나 미리 설정되어있는 부분을 덮어씌우는 작업을 해야했다. 따라서 프로젝트 내부적으로 .vscode/settings.json 파일을 만들어 필요한 설정을 추가했다.

`editor.formatOnSave` 옵션의 경우 저장 시점에 Prettier 가 자동으로 실행되게끔 해주는데 프로젝트 초기에 ESLint로 Prettier의 역할까지 병행하고자 했으므로 false로 설정해놨다. true로 설정하는 경우 Prettier와 ESLint가 충돌이 났으며 순수한 Airbnb 컨벤션에 맞추고 싶어서 Prettier 사용을 안하는게 맞다고 판단했었다.

## As Is

ESLint 의 —fix가 실행될 경우 styled-components의 template literal로 정의한 css의 indent에는 적용이 안되는 문제가 발생했다. 반면, Prettier를 사용하는 해당 indent 문제를 해결할 수 있었다.

## To Be

해결 방법을 요약해보면 ESLint에서 Prettier와 겹치는 formatting rule을 삭제([eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier))하도록 하고 ESLint에서 —fix를 실행 할 경우 Prettier의 formatting을 병행([eslint-config-prettier](https://github.com/prettier/eslint-config-prettier))하는 식으로 처리했다. 

```bash
$ yarn add -D eslint-plugin-prettier eslint-config-prettier prettier
// eslint-plugin-prettier : Prettier와 겹치는 formatting rule을 삭제
// eslint-config-prettier : Prettier의 formatting을 병행
```

```jsx
// .eslintrc.js
module.exports = {
  ...
  extends: [..., 'prettier'], 
  plugins: [..., 'prettier'],
  rules: {
    'prettier/prettier': ['error'], // .prettierrc가 없는 경우 ['error', { <설정> }]
		...
  },
	...
};
// 혹은 extends에 plugin:prettier/recommended만 추가하면 된다
// https://github.com/prettier/eslint-plugin-prettier#Recommended-Configuration
```

```jsx
// .prettierrc.js
module.exports = {
  tabWidth: 2,
	...
};
```

[eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier) 와 [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier) 을 devDependencies 로 설치 후 .eslintrc.js에 다음과 같이 Prettier를 병행하는 설정을 추가하면 기존 ESLint 컨벤션을 유지하면서 Prettier와의 충돌을 피할 수 있다. 

단, 이렇게 설정할 경우 ESLint만 사용하는 경우와 다르게 Prettier와 충돌하던 기존 rule이 disable 될 수 있다.(object-curly-newline, function-paren-newline 등) 

만약 해당 이슈를 해결하기 위해 Prettier 병행 없이 Airbnb의 순수한 컨벤션을 사용하고 싶은 사람도 있을 것이다. 이럴 경우 styled-components을 정의할 때 template literal 형태가 아닌 object 형태로 정의하면 된다. 이렇게 하면 별다른 설정 없이 기존 환경에서 문제를 해결할 수 있다.

## Caution

[이전 글](https://ideveloper2.tistory.com/104)들을 확인해보면 .vscode/config.js에 "prettier.eslintIntegration" 옵션을 활성화 해주면 충돌하지 않도록 할 수 있다고 되어있다. 하지만 2019년부터 해당 옵션이 [deprecated](https://github.com/prettier/prettier-vscode/issues/958#issuecomment-552275791) 되었으므로 주의해야 하며 위 해결법에 언급한 내용대로 설정을 해주어야 한다.

## ETC

찾다보니 [stylelint](https://stylelint.io/)라는 것도 있는 것 같다. 공식문서를 보니 CSS에 대한 린팅을 해주는 녀석인 것 같다. 추후에 기회가 되면 도입해보아야겠다. 

하는김에 airbnb/hooks 옵션을 추가하고자 했으나 hooks 들의 dependency 배열에 의도한 값만 넣은 경우 lint 에러가 발생하는 문제점이 있었다. 

## References

- [https://yceffort.kr/2020/11/retrospect-eslint-prettier](https://yceffort.kr/2020/11/retrospect-eslint-prettier)
- [https://khalilstemmler.com/blogs/tooling/prettier/](https://khalilstemmler.com/blogs/tooling/prettier/)