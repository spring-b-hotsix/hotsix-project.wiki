Welcome to the hotsix-project wiki!

<br>

## 우리 팀 약속
1. 건강 잘 챙기기!!!
2. 식사 잘 하셨는지 주기적으로 체크하기
3. 하루의 시작과 끝을 항상 함께하겠습니다. 
    - 9시 회의(오늘 하루 계획), 14시(점심 안부), 20시 30분(진행상황 공유 및 오늘 계획 마무리) 회의를 매일 진행하겠습니다.
4. 오늘 계획한 일들은 모두 마무리하기
5. TIL 매일 작성하기
<br><br>

## GitHub Rule
### 브랜치 전략
#### 브랜치 나누기
  - 메인 브랜치(main) - 배포용
  - 디벨롭 브랜치(dev)
  - 기능 단위 별 브랜치(feature/12/userSignUp)
<br>

#### 병합 순서
  - 이슈 작성 -> 기능 단위 별 브랜치 — 병합 → 디벨롭 브랜치 — 최종병합 → 메인 브랜치
	- dev에서 branch 생성 후 기능 구현 -> dev에 PR 요청 후 merge
	- dev에 merge 완료되면 각자 branch 삭제하기
	- merge 완료된 dev pull해서 새로운 branch 생성 후 추가 기능 구현
<br>

#### 기능 단위 별 브랜치
	- 기능개발 브랜치 : feature/{issue - number}/{featuer - name}
           ex) feature/2/board
	- 버그수정 브랜치 : fix/{issue - number}/{error contents}
           ex) fix/2/comment
<br><br>

### 머지 전략
	- 작성자 외에 1명이 승인 시 머지 되도록 전략 설정
<br><br>

### 컨벤션
#### Pull Request title 컨벤션
- [Feature] 새로운 기능 추가
- [Fix] 버그 수정
- [Docs] 문서 수정
<br><br>

#### Commit 컨벤션
- [Init] 기능 구현 시 필요한 파일 생성 → [Init] 회원가입 파일 생성
- [Update] 기능 구현 중 수정 → [Update] 로그인 기능 수정
- [Complete] 기능 구현 완료 → [Complete] 회원가입 완료
- [Refactor] 리팩터링 → [Refactor] ~~ 개선
<br>
