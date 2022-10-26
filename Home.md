![image](https://user-images.githubusercontent.com/50790145/198029049-2743a166-950d-4f4c-b9ba-bb7f1dda6995.png)

## 원티드 프론트 프리온보딩 7차 12 TEAM - Assignment 1 WIKI 👋🏻

> Week 1-1 주제 : 사전과제 Best Practice 산출(with. `동료학습`)


<br />
<br />


## 우리가 생각한 과제진행 방향

`우리가 정의한 동료학습이란 ?`

+ 정의 1 기재해주세요.

<br />

### 프로젝트 관리 방법 & 브랜치 컨벤션 설정

Base by. [Git Flow](https://techblog.woowahan.com/2553/) 

```javascript
main(root) // 최종 제출 브랜치
  -> develop  // 초기 설정만 완료된 dev 브랜치 -> 각 staged 마다 정제된 best practice 코드가 누적되는 브랜치
    -> 다영(영어로) // 초기 설정만 적용된 dev 브랜치로부터 생성한 "다영" 님 root 브랜치 (해당 브랜치에서 자유롭게 브랜치를 더 생성해도 상관 없음 !)
    -> 영민 // (이하 동일)
    -> 종현 // (이하 동일)
    -> ...
```
- PR(Pull Request) 등록 시, 타겟 브렌치가 `main` or `develop` 브랜치가 아닌 지 확인 권고 !
  - `main` 이나 `develop` 은 팀원들의 동의가 이뤄진 커밋만 머지되도록 합니다.
  - 그 외 `본인 브랜치(본인의 root 브랜치) <- 본인 브랜치로부터 파생된 하위 브랜치`로 PR을 올리는 경우는 자유롭게 진행해도 무방합니다.
- 해당 방식을 설정한 이유
  
  - 이유 1 작성해주세요.


<br />

### 커밋 메시지 컨벤션 설정

Base by. [Gitmoji](https://gitmoji.dev/) 

```javascript
// 자주 사용 예정 깃모지 모음
✨ = :sparkles: // 새로운 기능이 추가되었을 때
💄 = :lipstick: // UI, 스타일링 관련 작업일 때
🔨 = :hammer: // 코드를 리팩토링 할 때
🎨 = :art: // 코드의 형식 / 구조를 개선 할 때
🐛 = :bug: // 버그를 발견했을 때
🚑 = :ambulance: // 버그를 고칠 때
📝 = :memo: // 사소한 코드 또는 언어를 변경할 때
🔥 = :fire: // 코드 또는 파일 제거할 때
➕ = :heavy_plus_sign: // 의존성 패키지 추가했을 때
➖ = :heavy_minus_sign: // 의존성 패키지 제거했을 때
🐎 = :racehorse: // 성능을 향상시킬 때
♿️ = :wheelchair: // 접근성을 향상시킬 때
📚 = :books: // 문서를 쓸 때
✅ = :white_check_mark: // 테스트 관련 작업했을 때
🚀 = :rocket: // 배포, 개발 작업 과 관련된 모든 것
💚 = :green_heart: // CI 빌드를 고칠 때
🎉 = :tada: // 프로젝트 시작 & 초기화

/**
 * With References
 * + https://overcome-the-limits.tistory.com/6
 * + https://www.webfx.com/tools/emoji-cheat-sheet/
 */
```

- 상황에 맞춰서 정해진 범위내에서 사용
- 메시지는 한글 (기업전형 진행시, 해당 기업 컨셉에 언어는 변경)
- 사용 이유

  - 사용 이유 1 기재해주세요.


<br />
<br />

## 공통 기술 셋

`TypeScript(메인), JavaScript(서브)`

+ 사용이유 1

`React`

+ 사용이유 1 작성해주세요.

`styled-components`

+ 사용이유 1 작성해주세요.

`Vite`

+ 사용이유 1 작성해주세요.

`ESLint, Prettier`

+ 사용이유 1 작성해주세요.