## Init project & Apply sass style 

- css module, sass 스타일 적용 테스트   
- CRA에서는 css modules 기능을 제공하고 있다. [CRA- Adding a CSS Modules Stylesheet](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet)  
- css modules 사용하기
    - `import styles from './Button.module.css';`
    - `<button className={styles.error}>Error Button</button>;`
    - 컴파일 된 요소를 확인해보면 클래스명이 `[filename]_[classname]__[hash]` 로 적용된 것을 볼 수 있다. 해시값이 추가되기 때문에, 모듈을 사용하면 클래스명이 동일하더라도 중복 스타일이 적용되는 문제가 발생하지 않는다.  
- CRA 프로젝트에서 sass를 사용하려면 설치가 필요하다.  
    - sass 설치 `npm i -D sass`  
    - sass 컴파일을 해야 하는 줄 알았는데, sass 파일 그대로 연결해도 알아서 컴파일해준다.  
    - 컴파일 관련 package.json에 작성했던 것 메모로 남겨둔다.  
        - sass 컴파일 하기 `"sass": "sass ./index.scss:./index.css"`
        - "watch:sass": "npm run sass -- --watch"
        - "build:sass": "npm run sass -- --no-source-map"
        - `npm-run-all` 라이브러리를 설치하면 npm 명령어들을 함께 실행할 수 있다. 
            - run-s : sequentially  
            - run-p : parallel  
- `em`, `rem` 사용한 반응형 디자인
  - 폰트크기에 따라 여백을 지정할 때 `em`, `rem` 단위를 사용하게 된다.  
  - 이전에 `rem`을 쉽게 계산하기 위해서 body에 font-size를 `10px`로 고정한 적이 있다. 
  - 이렇게 했을 경우, 결국 body에서 폰트 사이즈가 고정되었기 때문에 온전한 반응형이라고 할 수 없다. 
  - 단순히 창을 120%로 늘리는 경우가 아니라, chrome 설정에서 글꼴 크기를 설정해보면 비교해볼 수 있다.   
    <img src="https://user-images.githubusercontent.com/81357083/129769655-c5766e90-e2e6-46e9-9d4c-86bec9fb927a.JPG" alt="chrome 글꼴크기 세팅" width="400"/>  
  - 글꼴 크기 자체를 크게 설정한 사용자의 경우, body에서 폰트 사이즈를 고정하면 사용자가 지정한 대로 보여줄 수 없다.
  - 즉, 글꼴 크기를 바꿔도 화면에서 변화가 없다. 
  - 이번 과제를 하면서는 폰트 사이즈를 고정하지 않고 온전한 반응형 디자인을 만들기 위해 신경써서 작업했다. 

📚 기타 참고
- h1 태그는 문서당 한개만 있는 것이 왜 seo에 좋을까?  
  - [2020년 seo 총정리 가이드 1- NXT](https://nxtseo.kr/seo/2020%EB%85%84-seo%EC%B4%9D%EC%A0%95%EB%A6%AC%EA%B0%80%EC%9D%B4%EB%93%9C-1)  
  - [Bing webmaster 검사에서 h1 태그 2개이상일 경우 오류](https://bravosis.tistory.com/entry/2%EA%B0%9C-%EC%9D%B4%EC%83%81-h1-%ED%83%9C%EA%B7%B8-%EC%98%A4%EB%A5%98)  
- sass에서 `/` 나누기 사용이 deprecated 된다.  
  - CSS 에서 속성값의 숫자를 분리하는 방법으로 `/`를 사용한다. `font: 16px / 22px serif;`  
    이와 구분하기 위해서, sass 에서 `/` 로 나누기 연산을 사용하려면 몇가지 조건을 만족해야 했다.    
    - 값 또는 그 일부가 변수에 저장되거나 함수에 의해 반환되는 경우 `width: $x / 2;`  
    - 값이 `()`로 묶여있는 경우 `height: (100px / 2);`    
    - 값이 다른 산술 표현식의 일부로 사용되는 경우 `font-size: 10px + 12px / 3;`  
  - CSS Grid나 rgb, hsl 속성에서도 `/`을 separator로 사용하는 문법이 추가되면서,  
    `/`이 나누기 연산으로 또는 `separator`로 사용되었는지 구분하는 것이 어려워졌다.  
  - sass는 CSS superset이기 때문에, `/`를 separator로만 사용하여 css 문법과 통일하고,  
    나누기 연산은 `math.div()` 함수를 사용하는 것으로 변경했다!  
  - [Breaking Change: Slash as Division](https://sass-lang.com/documentation/breaking-changes/slash-div)
