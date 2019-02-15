![vue-i18n](https://kazupon.github.io/vue-i18n/vue-i18n-logo.png)

몇가지 문제들로 인해서 현재 적용되있는 i18n 방식을 바꿀 필요가 있었다.

### As-is
- 모든 언어셋 파일이 app.js에 포함되기 때문에 언어셋 추가 시 app.js번들의 용량이 늘어나고 초기 로딩속도 증가 가능성
- 번들파일 내부에서 js모듈로 json을 동적으로 통합하여 사용하기 때문에 배포된 언어셋을 다른부서가 접근하기 용이하지 않음

### To-do
- 번들링되는 app.js 소스에서 언어셋을 분리하여 언어셋 추가시의 리스크 제거
- 소스 배포 시에 동적으로 통합된 언어셋 객체에서 json으로 변환한 파일을 동시 배포

******이 문제를 해결하기 위해 순서대로 적용한 내용들을 공유해본다.******

### Table of Contents
- [Code Splitting 적용](#CodeSplitting적용)
- [Test](#test)
- [한글](#1.한글)
---

## [Code Splitting 적용](CodeSplitting적용)

![i18n-before-split](images/i18n-before-split.png)

보이는 것처럼 app.js 에 언어셋이 모두 포함되어 있는 것을 볼 수 있다
> app.js 용량: 2.35mb

## 2. 언어셋 json 동적 생성 및 배포

# test

test

# 1.한글
한글