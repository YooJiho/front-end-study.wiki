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

## Vue Router

**설치**
<pre>
npm i vue-router --save
</pre>

## Router 구성
~~~js
import Vue from 'vue'
import VueRouter from 'vue-router'
import ViewFile from '../views/ViewFile.vue'

Vue.use(VueRouter);

export const router = new VueRouter({
  mode : 'history', // url에 기본적으로 삽입되어있는 해시값(#)을 제거해줌.
    routes : [
      {
	path : '/', // 메인 url을 호출했을 때
	redirect : '/view_url', // 바로 보내줄 url로 리다이렉트
      },
      {
	path : '/view_url', // url 주소
	component : ViewFile, // url 주소로 갔을 때 표시될 컴포넌트
      },
    ] 
});
~~~

## ※CSS Tip
~~~css
<style scoped> /* scoped를 사용하면 해당 컴포넌트 내에서만 스타일이 적용된다. (class겹칠 일 없음) */
.header {
    color:#fff;
    background-color:#42b883;
    display:flex;
    padding:8px;
}

.header .router-link-exact-active {
    color:#35495e;
}

.header a {
    color:#fff;
}
</style>
~~~

<pre>
※views에 있는 컴포넌트들은 라우터 정보만 가질 것을 권장한다. (data를 fetch하는 로직이 들어가는 것은 좋지 않음.)
</pre>

## axios
http통신을 편리하게 해주는 라이브러리

**설치**
<pre>
npm i axios --save
</pre>

## api 구조화
~~~js
import axios from 'axios';

// 1. HTTP Request & Response와 관련된 기본 설정
const config = {
    baseUrl : 'https://api.hnpwa.com/v0/',
}

// 2. API 함수들을 정리
function fetchNewsList() {
    return axios.get(`${config.baseUrl}news/1.json`);
}

export {
    fetchNewsList,
}
~~~

## this
- this는 기본적으로 전역을 가르킴.
- 새로운 인스턴트를 생성한 곳에서의 this는 해당 생성자 함수를 가르킴.
- 비동기 처리에 대한 this는 undefined를 가르키지만 화살표 함수를 쓴다면(=>) 동일하게 인스턴스를 가르킬 수 있음.

~~~js
function sub(a,b) {
  console.log(this); // 전역을 가르킴
  return a+b;
}

function Vue(el) {
  console.log(this); // 생성자 함수를 가르킴
  this.el = el;
}
new Vue('#app');

function()
.then(response => console.log(this)) // 생성자 함수를 가르킴
.catch(error => console.log(error));
~~~

## 자바스크립트 비동기 처리

###Callback

~~~js
function fetchData() {
  // 1
  var result = [];
  // 3
  $.ajax({
    url : '',
    success : function(data) {
      result = data;
    }
  })
  // 2
  console.log(result);
}
//자바스크립트의 특성상 데이터 요청 후 바로 다음 코드를 실행함.
~~~

### Promise
- 콜백지옥에서 벗어나기 위한 방법.
~~~js

~~~







