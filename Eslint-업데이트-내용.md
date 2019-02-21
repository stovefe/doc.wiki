eslint 최신버전에서 추가된 내용과 적용하며 수정한 내용들을 공유합니다. (3월 중 적용 예정)
> 추 후 새로운 rule 적용시마다 업데이트 될 예정입니다.

## 적용중인 eslint 버전
```json
"eslint": "5.13.0",
"eslint-config-standard": "12.0.0",
"eslint-friendly-formatter": "4.0.1",
"eslint-loader": "2.1.2",
"eslint-plugin-import": "2.16.0",
"eslint-plugin-jest": "22.2.2",
"eslint-plugin-node": "8.0.1",
"eslint-plugin-promise": "4.0.1",
"eslint-plugin-standard": "4.0.0",
"eslint-plugin-vue": "5.1.0",
```

## Rules

### [vue/no-unused-components](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/no-unused-components.md)
> 템플릿 내에서 사용하지 않는 컴포넌트 선언을 허용하지 않습니다.

이 룰은 템플릿에서 사용되지 않은 컴포넌트를 보고합니다.

### [vue/order-in-components](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/order-in-components.md)
> 컴포넌트 객체 내 속성의 순서를 적용합니다.

이 룰은 컴포넌트에서 선언된 속성의 순서를 유지하도록합니다. ([추천하는 순서 참고](https://vuejs.org/v2/style-guide/#Component-instance-options-order-recommended))

추천순서와 기존코드의 최소한의 변경점을 고려하여 현재 적용되어 있는 순서 입니다.
```js
'vue/order-in-components': ['error', {
    'order': [
        'name',
        'components',
        'directives',
        'filters',
        'el',
        'parent',
        'functional',
        'extends',
        'mixins',
        'provide',
        'inject',
        'inheritAttrs',
        'model',
        ['props', 'propsData'],
        'data',
        'computed',
        'watch',
        'methods',
        ['template', 'render'],
        'renderError',
        'LIFECYCLE_HOOKS'
    ]
}]
```

### [vue/name-property-casing](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/name-property-casing.md)+
> 컴포넌트 `name` 속성에 대해 지정 Case를 적용합니다. (default: `PascalCase`)

이 룰은 일관성을 위해 `name`속성의 Case를 통일하는 것에 목적을 두고 있습니다.

### [vue/no-multi-spaces](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/no-multi-spaces.md)
> 템플릿 내에 복수의 공백을 허용하지 않습니다.

이 룰은 들여 쓰기에 사용되지 않는 태그에서 여러 공백을 제거하는 것을 목표로합니다.

### [vue/attribute-hyphenation](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/attribute-hyphenation.md)
> 템플릿 내에 `attribute` 및 `props` 바인딩 시 지정 Case를 적용합니다. (default: `kebal-case`) 

이 룰은 Vue 템플릿의 컴포넌트에 하이픈으로 연결된 특성 이름을 사용하도록 합니다.

### [vue/return-in-computed-property](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/return-in-computed-property.md)
> `computed` 속성에 `return` 문이 있는지 확인합니다.

이 룰은 `return` 문이 `computed`에 있도록 강제합니다.

### [vue/no-side-effects-in-computed-properties](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/no-side-effects-in-computed-properties.md)
> computed 속성에서 사이드이펙트를 허용하지 않습니다.

이 규칙은 `computed`에 사이드이펙트를 일으키는 코드를 방지하기위한 것입니다. 

`computed` 내부의 사이드이펙트 코드는 매우 나쁜 습관으로 간주됩니다.

코드를 예측할 수없고 이해하기 어렵게 만듭니다.

기존에 존재하던 코드는 사이드이펙트가 발생할 수 있기에 임시로 비활성화 처리 해놓았습니다.

`/* eslint-disable vue/no-side-effects-in-computed-properties */` (코드 검색)

추 후 문제가 없게끔 각 담당자께서 별도의 제거 작업이 필요할 것 같습니다.

### [vue/require-prop-types](https://github.com/vuejs/eslint-plugin-vue/blob/master/docs/rules/require-prop-types.md)
> props에 타입 정의가 필요합니다.

이 룰은 props문에 타입 정의가 포함되도록합니다
