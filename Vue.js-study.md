## Vue CLI

_vue cli < 2.9.x_
<pre>
※vue i -g vue-cli
vue init webpack-simple project-name
*node modules 설치를 위해 npm i을 한번 해줘야함
</pre>

_vue cli > 3.x_
<pre>
※npm i -g @vue/cli
vue create project-name
</pre>

## Vue CLI 2.x vs 3.x
> 웹팩 설정 파일
> - 2.x : 노출 x
> - 3.x : 노출 O

> 프로젝트 구성
> - 2.x : github의 템플릿 다운로드
> - 3.x : 플러그인 기반으로 기능 추가

> ES6에 대한 이해가 필요 >> 3.x

## ESLint
- 자바스크립트 권장 문법을 체크해줌.
* ESLint 끄는 법.
~~~js
// vue.config.js
module.exports = {
  lintOnSave: false, // eslint를 끈다.
}
~~~










