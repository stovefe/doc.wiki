![vue-i18n](https://kazupon.github.io/vue-i18n/vue-i18n-logo.png)

몇가지 문제들로 인해서 현재 적용되있는 i18n 방식을 바꿀 필요가 있었다.

### As-is
- 모든 언어셋 파일이 app.js에 포함되기 때문에 언어셋 추가 시 app.js번들의 용량이 늘어나고 초기 로딩속도 증가 가능성
- 번들파일 내부에서 js모듈로 json을 동적으로 통합하여 사용하기 때문에 배포된 언어셋을 다른부서가 접근하기 용이하지 않음

### To-do
- 번들링되는 app.js 소스에서 언어셋을 분리하여 언어셋 추가시의 리스크 제거
- 소스 배포 시에 동적으로 통합된 언어셋 객체에서 json으로 변환한 파일을 동시 배포

**이 문제를 해결하기 위해 순서대로 적용한 내용들을 공유해본다.**

### 목차
- [Code Splitting 적용](#code-splitting-적용)
- [언어셋 json 동적 생성 및 배포](#언어셋-json-동적-생성-및-배포)

---

## collapsible markdown?

<details><summary>CLICK ME</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</p>
</details>


## Code Splitting 적용

### As-is
![splitting 전 app.js 번들 내용](images/i18n-code-splitting/i18n-before-split.png)
> 빌드 후 app.js 번들 내용(app.js 용량: 2.35mb)

![i18n-before-split](images/i18n-code-splitting/i18n-before-split-code.png)
> static/i18n/index_page.js

보이는 것처럼 app.js 에 언어셋이 모두 포함되어 있는 것을 볼 수 잇다

VueI18n 인스턴스 생성시에 messages값에 모든 언어셋을 가져와 할당해주고 있기 때문이다

이부분의 수정이 필요하다. 초기 로드시 필요한 디폴트 언어셋을 지정한 후

현재 쿠키에 저장된 언어를 파악하여 비동기로 추가 로드하는 방식으로 진행하였다.

### To-do
![static/i18n/index_page.js](images/i18n-code-splitting/i18n-after-split-code.png)
> static/i18n/index_page.js

![i18n-after-split-code2](images/i18n-code-splitting/i18n-after-split-code2.png)
> static/i18n/i18nLoader.js

index_page.js 파일에서 디폴트 언어셋을 en으로 지정하였고

fallbcakLocale옵션(디폴트지정)과

비동기로 현재 언어를 로드해오기 전, 디폴트 언어셋에 지정되지 않은 키값이 있을경우 뜨게되는 warnning을 무시하기 위한

silentFallbackWarn: true를 추가해주었다.

그리고 추가적으로 현재 쿠키에 설정되어있는 언어셋을 로드하기 위해 loadLanguagAsync함수를 호출한다.

```
loadLanguagAsync함수에서는 로드 해 온 후
- i18n.locale = cookieLocale로 현재 언어 설정 
- axios.default.header.common['Accept-Language']설정 (html lang속성변경은 따로 해주지 않았다. 현재 GNB로직에 추가되있음)
- i18n.setLocalMessage 메서드를 호출하여 messages에 현재 언어셋 추가
```

작업들을 진행하고 이미 로드가 된 언어셋일 경우에는 추가 로드를 하지 않는다.

> 사실 GNB에서 언어셋 변경시에 쿠키정보를 변경하고 페이지 전체를 리로드하기 때문에 
messages에 2개를 초과하여 언어셋이 들어갈 일이 없지만, 추 후 url의 언어를 변경해주고
페이지를 리로드 하지 않고 동적으로 vue-router 렌더링을 하도록 변경된다고 하더라도 
route 변경시에 loadLanuageAsync 함수를 호출하도록 하여 쉽게 대응할 수 있다.

![splitting 후 app.js 번들 내용](images/i18n-code-splitting/i18n-after-split.png)
> 빌드 후 app.js 번들 내용(app.js 용량: 2.11mb)

![splitting 후 분리된 언어셋 청크파일들](images/i18n-code-splitting/i18n-after-split2.png)
> 빌드 후 분리된 언어셋 청크파일들

app.js 번들 파일에 en을 제외한 나머지 언어셋이 분리된것을 확인할 수 있다.

---

## 언어셋 json 동적 생성 및 배포

app.js의 번들파일에서 언어셋 분리로 줄인 파일크기는 근소하지만,

추 후 추가되는 언어셋이 많아질 수록 그 이점은 올라가게 되며, 추가 시의 부담이 사라지는 작업이었다.

이 후로 진행한 작업은 모든 언어셋을 json형식으로 서버에 배포시 같이 배포되도록 하기 위한 별도의 작업이다.

![i18n언어셋 json 생성기](images/i18n-code-splitting/i18n-write-json.png)
> scripts/writeI18nJsonFile.js

우선 json파일이 저장될 폴더는 `dist/assets/i18n`이다. `createDirectory` 에서 폴더가 있는지 체크하여 없으면 폴더를 생성한다.

서비스별로 i18n json 파일이 code, common, components로 세세하게 분리되어 있고 `index_${service}.js`에서 통합하여 export하고 있다.

언어별 배열(LANGS, 추 후 언어셋 추가)을 돌아 `index_${service}.js`파일을 불러오는 비동기 배열로 변경하여
Promise.all에 넣어주어서 병렬로 데이터를 로드해온다.

로드가 된 후에 then로직에 writeJson에서 가져온 객체를 json으로 변경하여 생성한다.

![npm script](images/i18n-code-splitting/i18n-write-script.png)
> npm script `writeI18n`

빌드 후에 writeI18n 실행 로직을 추가로 해준다.

![json생성 완료 메시지](images/i18n-code-splitting/i18n-write-result.png)
> json생성 완료 메시지

> 빌드 리포팅을위해 `npm run build --report`로 실행할 시에는 리포트페이지 로드를 위해 로컬 서버를 띄우기 때문에 build후 `npm run writeI18n`이 실행되지 않는다.
`npm run build`로 실행할 경우에만 생성됨.

## Result
이렇게 해서 i18n 언어셋 코드 스플리팅과 json 동적 생성 배포를 완료하였다.

다만, 언어셋 청크파일이 이상하게 중복되어 나뉘는 것처럼 느껴지는 부분이 있는데 이는 확인이 어려워 해결하지 못했다.(실행에 문제는 없음)

추 후 원인파악을 계속 해나가야 하겠다. (원인을 아시는 분께서는 제보 부탁드립니다 TT)

코드스플릿팅은 index_page(카페), index_square(광장) 쪽만 적용하였습니다.

## 참고
[Lazy loading translations](https://kazupon.github.io/vue-i18n/guide/lazy-loading.html)