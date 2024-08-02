## Merge strategy

- feature → develop or release
    - `squash`
- release or develop → main
    - `rebase`

## Commit Convention

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 수정
- `style` : 코드 포맷팅
- `refactor` : 코드 리팩토링
- `test` : 테스트 코드
- `chore` : 빌드 업무 수정, 패키지 매니저 수정 등
- `comment` : 주석 추가 및 수정

```bash
git commit -m 'feat: New feature'
```

## Branch Convention

- `feat` or `featrue` : 새로운 기능 추가 브랜치
- `fix` or `hotfix` : 버그 수정 브랜치
- `refactor` : 코드 개선 브랜치

```bash
feat/new-feature
fix/bug
```