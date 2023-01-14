# 🕵️ 커밋 컨벤션

### 커밋 메시지
- 가능한 **한글**로 작성
- 기능 구현 시 가능한 **세부적으로 커밋** 작성
- `Prefix: 내용` 형태로 작성
```
 (예시) 로그인 버튼 기능구현 후
 feat: 로그인 버튼
```

### 커밋 메시지 Prefix
| Prefix | 내용 | 
| ---  | ----------------------- | 
| `feat` | 새로운 **기능을 추가**할 경우 |
| `rename` | 파일 혹은 폴더명을 수정하거나 옮기는 경우 |
| `remove` | 파일을 **삭제하는 작업**만 수행한 경우 |
| `design` | CSS등 사용자 UI 디자인 변경
| `comment` | 필요한 **주석** 추가/삭제/수정한 경우
| `docs` | 문서를 수정한 경우
| `style` | 코드 포맷(세미 콜론, prettier) 수정한 경우
| `refactor` | 프로덕션 코드 **리팩토링**(변수명 개선 등)
| `chore` | 빌드 태스크 업데이트, 패키지 매니저 설정 (실제 production 코드 변경은 없음) ex. package.json 변경

# 🧩 GIT 모델
<div align="center">
<img src="https://user-images.githubusercontent.com/105067764/212469697-23b193b6-3f8b-441d-a49c-2b59eb2ec8b3.png" width="70%" />
<p><i>모델 모식도</i></p>
</div>

### GitHub
- `원본 레포 Fork` → `개인 레포`
  - 로컬에서 git clone 후 `develop 브랜치`를 기준 `작업 브랜치`를 만들어 진행
  - 작업 완료시 `원본 레포`로 PR 제출
    - 작업 브랜치명: `feature/login-button`
    - PR시 : `develop` ← `feature/login-button`
- PR merge 시 개인 레포의 develop 브랜치의 `Sync fork`버튼을 눌러 `최신상태`로 동기화 하고, 작업 시 로컬에서 git pull 한다.
<div align="center">
<img src="https://user-images.githubusercontent.com/105067764/212470252-f0700356-b19e-4e1d-80ce-a6508bf8f499.png" width="70%" />
</div>
