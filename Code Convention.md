# Code and Project Convention (JS/TS - Next.js)

## Basic Principles
1. 가독성을 최우선으로 한다. (코드가 문서와 주석을 대신할 수 있어야한다.)
2. 코드가 주석을 대신할 수 없는 경우 최대한 자세하게 주석을 작성한다.
3. 예외가 발생하였을 경우 최대한 빨리 Assert 또는 오류가 발생하도록 작성한다.
4. 함수는 최대한 빨리 종료되어야한다.
5. 일반적인 경우 IDE의 자동 서식에 따른다. JavaScript와 TypeScript는 ESLint와 아래에 정해진 규칙에 따른다.
6. 세미콜론(;)과 타입 힌트를 최대한 사용한다.
7. const와 let 키워드를 구분하여 사용한다.

## Nomenclature
### Principles
1. 모든 스코프에서 UnderScore(_)로 시작하는 것을 지양한다. (아래 지정된 경우 제외)
2. 반복문 등에서 사용하는 임시 지역 변수 이외 명칭의 줄임말 사용은 지양한다.
    - ID 등 명칭으로 사용하는 경우 제외
    - 줄임말은 모두 대문자로 표기한다.
3. 값을 반환하는 함수 또는 메서드와 이름은 무엇을 반환하는 것인지 알 수 있도록 한다.

### Class
1. Pascal Case를 따른다.
    ```
    class PascalCase {}
    ```

### Function / Method
1. Camel Case를 따른다.
2. 동사-명사 형태로 작명을 지향한다.
    ```
    function getCamelCase () {}
    const setCamelCase = () => {};
    ```
3. 다음에 경우 동사 부분에 경우 정해진 단어를 사용한다
    - get : O(1) 이하의 시간복잡도를 가지는 어떤 값을 가져오기 위한 기능의 메서드 (ex. 필드 리턴)
    - load : O(1) 초과의 시간복잡도를 가지는 어떤 값을 가져오기 위한 기능의 메서드
    - set : 필드의 값을 설정하기 위한 메서드
    - equal : boolean 값을 반환하는 값을 비교하는 메서드
    - is : boolean 형태의 변수를 리턴하는 메서드, O(n) 이하의 시간복잡도를 가지는 값을 비교하거나 확인하는 메서드
    - use : 상태 관리 (Storage), 커스텀 훅 등의 메서드
4. 컴포넌트의 경우 Pascal Case를 따를 따른다.
5. 컴포넌트의 경우 Button, Select 등 태그의 이름을 컴포넌트의 이름으로 사용할 경우 가장 마지막에 작성한다.
    ```
    function Container() => {};
    const FormInput = () => {};
    ```

### Variable
1. Camel Case를 따른다.
    ```
    let camelCase: number = 0;
    ```
2. 상수의 경우 Screaming Snake Case를 사용한다.
    ```
    const SCREAMING_SNAKE_CASE: number = 8;
    ```

### Directory, File
1. Kebab Case를 따른다.
    ```
    /kebab-case
    /kebab-case.ts
    /kebab-case.tsx
    ```
2. /src/app 내에서 라우팅과 관련없는 파일은 UnderScore(_)를 사용한다.
    ```
    /src/app/_not-routing.tsx
    ```
3. /src/app 내에서 라우팅과 관련없는 구조화를 위한 디렉토리는 ()를 사용한다.
    ```
    /src/app/(root)
    ```
4. 컴포넌트와 컴포넌트 css 파일은 동일 레벨의 디렉토리에 컴포넌트와 동일한 파일명을 사용한다.
    ```
    /src/app/page.tsx
    /src/app/page.module.css
    ```

## Next.js
1. App 라우터와 src 디렉토리를 사용한다.
2. 아래에 지정된 디렉토리 구조를 따른다.
3. 함수형 컴포넌트의 사용을 지향한다.
4. 서버 컴포넌트의 사용을 지향한다.
5. import 경로는 아래에 지정된 Path Alias의 사용을 지향한다.
6. 컴포넌트의 상태는 해당 컴포넌트에서 관리한다.

## Default Project Directory Structure
```
|--- public/
|------- fonts/
|------- images/
|------- svgs/
|--- src/
|------- app/
|----------- (root)
|--------------- page.tsx
|--------------- page.module.css
|----------- (layout)
|--------------- layout.tsx
|--------------- layout.module.css
|----------- (loading)
|--------------- loading.tsx
|--------------- loading.module.css
|----------- (not-found)
|--------------- not-found.tsx
|--------------- not-found.module.css
|----------- favicon.ico
|------- components/
|------- constants/
|------- hooks/
|------- i18n/
|------- services/
|------- store/
|------- styles/
|------- types/
|------- utils/
|------- middleware.ts
|--- .gitignore
|--- eslint.config.mjs
|--- next-env.d.ts
|--- next.config.ts
|--- package-lick.json
|--- package.json
|--- README.md
|--- tsconfig.json
```