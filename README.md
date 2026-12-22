# 《두드리기》 웹진 v2 배포 가이드

## 1. 꼭 먼저 해 주세요 (보안)
기존 `index.html`에 관리자 비밀번호와 GitHub Personal Access Token(`ghp_...`)이 공개 코드에 노출돼 있었습니다.
- GitHub → 오른쪽 위 프로필 → **Settings** → **Developer settings** → **Personal access tokens**
- 기존 `doodledoodle`용 토큰을 **Delete / Revoke** 해 주세요.
- 새 버전(v2)은 **토큰과 비밀번호를 전혀 사용하지 않습니다.**

## 2. GitHub Pages 반영 (드래그&드롭 1분)
1. `https://github.com/iamseulkiwoo/doodledoodle` 접속
2. **Add file → Upload files** 클릭
3. 이 폴더의 **`index.html`** 과 **`data.json`** 두 개를 올려 덮어쓰기 → **Commit changes**
   - 기존 **`note.pdf`** 는 그대로 두시면 자동 연결됩니다! (`doodle note.pdf` 중복 파일은 나중에 지워도 됩니다.)
4. 1~2분 뒤 `https://iamseulkiwoo.github.io/doodledoodle/` 새로고침!

## 3. 새 호수 발행 방법 (토큰 0개 · 영구 반영)
1. 사이트 상단 **`편집실`** 클릭
2. 호수·제목·본문·PDF 주소(예: 레포에 올린 `issue01.pdf` 또는 Google Drive 공유 링크)·평행선 항목 작성
3. **`data.json 내려받기`** 클릭
4. GitHub 레포에 `data.json` 덮어쓰기 업로드 → **전 세계 모든 방문자에게 즉시 영구 반영!**

## 4. 무료 구독 이메일 실수신 연결 (선택)
현재는 `subscribeEndpoint`가 비어 있어 구독 신청 시 기본 메일 앱(`mailto:`)으로 연결됩니다.
나중에 **Formspree**(무료 플랜) 또는 **Google Form** 엔드포인트를 만들어 `편집실 → 기본 설정 → 구독 접수 URL`에 넣으면 버튼 한 번으로 이메일이 자동 수집됩니다.
