# 커밋 컨벤션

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
| `feat` | 새로운 기능을 추가할 경우 |
| `rename` | 파일 혹은 폴더명을 수정하거나 옮기는 경우 |
| `remove` | 파일을 삭제하는 작업만 수행한 경우 |
| `design` | CSS등 사용자 UI 디자인 변경
| `comment` | 필요한 주석 추가/삭제/수정한 경우
| `docs` | 문서를 수정한 경우
| `style` | 코드 포맷(세미 콜론, prettier) 수정한 경우
| `refactor` | 프로덕션 코드 리팩토링(변수명 개선 등)
| `chore` | 빌드 태스크 업데이트, 패키지 매니저 설정 (실제 production 코드 변경은 없음) ex. package.json 변경

# git 모델
<div align="center">
<img src="https://user-images.githubusercontent.com/105067764/212469697-23b193b6-3f8b-441d-a49c-2b59eb2ec8b3.png" width="70%" />
</div>