# 🛒 오픈마켓 프론트엔드 프로젝트 위키

HTML, CSS, JavaScript, Sass 기반의 오픈마켓 서비스 개발을 위한 팀 협업 가이드입니다.  
모든 팀원이 같은 기준으로 작업할 수 있도록 코드 작성, 커밋, PR 리뷰 방식 등을 명확히 정의합니다.

---
## 📌 목차

1. [코드 컨벤션](#-코드-컨벤션)
2. [커밋 컨벤션](#-커밋-컨벤션)
3. [PR 템플릿 및 리뷰 가이드](#-pr-템플릿-및-리뷰-가이드)
---
## 🧑‍💻 코드 컨벤션

### ✅ HTML
- 들여쓰기: 4칸
- 태그는 소문자로 작성
- 속성 순서: id → class → name → data-* → src/href → 기타
- 모든 태그는 명확하게 닫기 (`<img />`, `<input />` 제외)
- 의미에 맞는 시멘틱 태그 사용 권장 (`<section>`, `<nav>`, `<main>` 등)

```html
<!-- Bad -->
<div class="btn" id="submit">제출</div>

<!-- Good -->
<button id="submit" class="btn">제출</button>
```
### ✅ Sass / SCSS
- 사용 문법: `.scss`
- 들여쓰기: 4칸
- 변수, 믹스인, 함수는 `kebab-case` 사용 (`$primary-color`)
- 클래스는 BEM 네이밍 (`.block__element--modifier`)
- Nesting은 2단계까지만 허용
- 공통 스타일은 `_variables.scss`, `_mixins.scss` 등으로 분리
``` scss
.button {
    &--primary {
        background-color: $primary-color;
    }
}
```
### ✅ JavaScript

- 문법: ES6+
- 들여쓰기: 4칸
- `const`, `let` 사용 (`var` 사용 금지)
- 세미콜론(;) 필수
- 변수/함수명은 `camelCase`, 클래스명은 `PascalCase`
- 한 파일에는 하나의 주요 기능만 구현
```js
const fetchProducts = async () => {
    const res = await fetch('/api/products');
    return res.json();
};
```
### ✅ 폴더 구조
```csharp
📁 src/
    ├── 📁 assets/           // 이미지, 아이콘, 폰트 등
    ├── 📁 styles/           // Sass 스타일 관련
    │   ├── base/            // 초기 세팅, 글꼴, 리셋 스타일 등
    │   ├── components/      // 공통 UI 컴포넌트
    │   ├── layout/          // 레이아웃 (header, footer 등)
    │   └── utils/           // _variables, _mixins 등
    ├── 📁 components/       // JavaScript UI 컴포넌트
    ├── 📁 pages/            // 각 페이지별 JS/HTML
    ├── 📁 services/         // API 호출 모듈
    ├── 📁 utils/            // 공통 유틸 함수
    └── index.html
```
## 💬 커밋 컨벤션

### ✅ 브랜치 전략 (GitHub Flow)
- `main`: 배포 가능한 상태
- `feature/기능명`: 기능 개발
- `fix/버그명`: 버그 수정
- `hotfix/긴급수정`: 운영 긴급 수정
---
### ✅ 커밋 메시지 형식 (Conventional Commits)
```php-template
<type>(<scope>): <subject>
[본문 (선택)]
```

|Type|설명|
|---|---|
|`feat`|새로운 기능 추가|
|`fix`|버그 수정|
|`style`|포맷팅, 세미콜론 등 문법 수정|
|`refactor`|리팩토링 (기능 변화 없음)|
|`docs`|문서 수정|
|`chore`|빌드, 설정 파일, 패키지 등|
|`test`|테스트 코드 추가/수정|
|`perf`|성능 개선|
```bash
feat(cart): 장바구니 상품 추가 기능 구현
fix(api): 상품 조회 실패 시 오류 처리
```

### ✅ 이슈 연결 방법
커밋 메시지나 PR 설명에 다음 키워드로 자동 연결 가능:
```nginx
Closes #이슈번호
Fixes #이슈번호
Resolves #이슈번호
```
## 🔁 PR 템플릿 및 리뷰 가이드
### ✅ 기능 개발 PR 템플릿
```md
## 🔨 작업 내용
- 구현한 기능 요약

## ✅ 완료 조건
- [ ] 기능 정상 작동 확인
- [ ] 기존 기능에 영향 없음

## 📎 관련 이슈
Closes #

## 💬 기타 참고 사항
- 리뷰 중점 확인 포인트 등
```
✅ 버그 수정 PR 템플릿
```md
## 🐞 버그 내용
- 어떤 문제를 수정했는지

## 🔧 수정 사항
- 어떤 방식으로 해결했는지

## 📎 관련 이슈
Fixes #

## ✅ 테스트 확인
- [ ] 수정 후 기능 정상 작동
```

### ✅ PR 리뷰 가이드라인

- 최소 **1명 이상**의 팀원 승인이 필요
- 아래 항목을 중점 확인:
    - UI 및 기능 정상 작동 여부
    - 불필요한 코드 또는 `console.log` 제거 여부
    - 명확하고 일관된 변수/함수명
    - 재사용 가능한 코드 구성
---
### ✅ PR 크기 제한 가이드
- 변경 파일 수 또는 코드가 **200줄 이상이면 분리** 권장
- 너무 많은 변경은 리뷰 속도와 품질 모두 저하됨
- 작은 단위의 작업을 여러 PR로 나누는 것이 좋음
---
✅ 이 문서는 프로젝트 진행 중 업데이트될 수 있습니다.  
팀원 모두가 일관된 기준으로 작업할 수 있도록 정기적으로 확인 바랍니다.
