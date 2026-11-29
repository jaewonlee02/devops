# 새 PC 세팅 및 이어하기 가이드

다른 PC로 작업물과 대화 기록을 그대로 옮겨서 바로 작업을 이어가는 2가지 방법입니다.

---

## 방법 1: GitHub 프라이빗 레포(`devops-private`)에서 가져오기 (가장 간단)

새 PC에서 터미널(PowerShell 또는 WSL Ubuntu)을 열고 아래 순서대로 실행합니다.

```bash
# 1. GitHub CLI 로그인 (브라우저 로그인)
gh auth login

# 2. 정리된 프라이빗 레포 클론 (태그까지 모두 포함됨)
git clone https://github.com/jaewonlee02/devops-private.git devops
cd devops

# 3. 기존 공개 레포를 별도 원격(origin-public)으로 연결해 두기 (선택)
git remote add origin-public https://github.com/jaewonlee02/devops.git

# 4. .gitignore로 제외된 로컬 비밀 파일 복원
cp guestbook/k8s/secret.yaml.example guestbook/k8s/secret.yaml
cp guestbook/.env.example guestbook/.env
# 필요 시 guestbook/k8s/secret.yaml과 guestbook/.env 안의 비밀번호를 "devops1234" 등으로 수정
```

---

## 방법 2: 오프라인 USB 번들(`devops-transfer-bundle.zip`)로 옮기기

인터넷/로그인 없이 USB나 외장하드로 통째로 옮기고 싶을 때는 `c:\Users\Public\devops\devops-transfer-bundle.zip` 파일을 새 PC로 복사해 압축을 푼 뒤 아래를 실행합니다.

```bash
# 압축 해제한 폴더에서 실행 (모든 브랜치, 커밋, 태그가 포함된 git bundle)
git clone devops.bundle devops
cd devops

# 원격 저장소 다시 연결 (필요 시)
git remote set-url origin https://github.com/jaewonlee02/devops-private.git

# 로컬 비밀 파일 복원
cp guestbook/k8s/secret.yaml.example guestbook/k8s/secret.yaml
cp guestbook/.env.example guestbook/.env
```

---

## 주의: 최종 공개 레포(`jaewonlee02/devops`)로 올리기 전에 꼭 할 일

1. **개인 대화 백업 폴더(`_handoff/`) 삭제**
   - `_handoff/CONVERSATION_LOG.md`, `RESUME_PROMPT.md`, `NEXT_PC_GUIDE.md`는 개인 이동용 기록이므로 공개 레포에 올리기 전에 삭제하세요.
   ```bash
   git rm -r _handoff
   git commit -m "chore: remove personal handoff notes"
   ```
2. **공개 레포(`jaewonlee02/devops`) 브랜치 정리**
   - GitHub 웹 `Settings → General → Default branch`를 `hi`에서 `main`으로 변경
   - 열려 있는 이전 PR(`#1`, `#4`~`#10`, 특히 `ops/revert-scale`) 닫기
   - 정리된 `main`과 태그(`git push <공개원격> main --tags`) 반영 후 `Rulesets`에서 `main` 브랜치 보호 설정
3. **대화 파일 위치 참고**
   - 전체 대화 원문: `_handoff/CONVERSATION_LOG.md`
   - AI 이어하기 요약/프롬프트: `_handoff/RESUME_PROMPT.md`
