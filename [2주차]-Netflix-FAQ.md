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


📚 참고했던 사이트 
- h1 태그는 문서당 한개만 있는 것이 왜 seo에 좋을까?  
  - [2020년 seo 총정리 가이드 1- NXT](https://nxtseo.kr/seo/2020%EB%85%84-seo%EC%B4%9D%EC%A0%95%EB%A6%AC%EA%B0%80%EC%9D%B4%EB%93%9C-1)  
  - [Bing webmaster 검사에서 h1 태그 2개이상일 경우 오류](https://bravosis.tistory.com/entry/2%EA%B0%9C-%EC%9D%B4%EC%83%81-h1-%ED%83%9C%EA%B7%B8-%EC%98%A4%EB%A5%98)
