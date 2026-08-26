# WORKORDER — skazka-reader Vercel 배포

> 이 문서는 Claude Code가 이 폴더에서 수행할 작업 지시서입니다.

## 목표

이 폴더의 정적 웹앱(러시아어 동화 TTS 낭독기)을 GitHub 저장소에 올리고 Vercel에 프로덕션 배포하여, 공개 URL을 사용자에게 보고한다.

## 프로젝트 개요

- `index.html` — 앱 전체 (단일 파일, HTML/CSS/JS 인라인). Web Speech API로 러시아어 TTS 낭독, 문장별 하이라이트, 속도·음성 조절, localStorage 저장 목록.
- `vercel.json` — cleanUrls 설정만 있음.
- `README.md` — 프로젝트 설명.
- **빌드 과정 없음.** 정적 파일 그대로 배포한다. 프레임워크 프리셋은 `Other`, Build Command와 Output Directory는 비워 둔다.

## 사전 확인

작업 시작 전에 확인하고, 없으면 사용자에게 알린 뒤 설치를 안내한다:

1. `git --version`
2. `gh auth status` — GitHub CLI 로그인 여부. 미로그인 시 `gh auth login` 안내.
3. `node --version` — Vercel CLI 실행용 (npx 사용 가능).

## 작업 단계

### 1. Git 저장소 초기화

```bash
git init
git add index.html vercel.json README.md WORKORDER.md
git commit -m "feat: 러시아어 동화 TTS 낭독기 초기 버전"
```

### 2. GitHub 저장소 생성 및 푸시

```bash
gh repo create skazka-reader --public --source=. --push
```

- 저장소 이름이 이미 있으면 사용자에게 다른 이름을 물어본다.

### 3. Vercel 배포

우선 CLI 방식을 시도한다:

```bash
npx vercel --prod
```

- 처음 실행 시 Vercel 로그인이 필요하다. 브라우저 인증 흐름을 사용자에게 안내한다.
- 프로젝트 설정 질문에는: scope는 사용자 개인 계정, 새 프로젝트로 생성, 프로젝트명 `skazka-reader`, 디렉터리는 현재 폴더(`./`), 설정 덮어쓰기 없음(No).
- CLI가 곤란하면 대안: https://vercel.com/new 에서 `skazka-reader` 저장소를 Import → Framework Preset `Other` → 빌드 설정 비운 채 Deploy 하도록 안내한다. GitHub 연동 배포 시 이후 push마다 자동 재배포된다.

### 4. 검증 및 보고

1. 배포 URL(`https://skazka-reader*.vercel.app`)을 열거나 `curl -sI <URL>` 로 HTTP 200 확인.
2. 사용자에게 최종 URL 보고. 브라우저에서 예시 동화의 ▶ 낭독 버튼이 동작하는지 직접 확인해 보도록 안내한다.

## 주의사항

- `index.html`의 앱 로직(특히 강세 기호 U+0301 제거 로직, 문장 분할 정규식)은 **수정하지 않는다**. 코드 변경은 사용자가 명시적으로 요청할 때만 한다.
- 서버 코드·API 키 불필요. TTS는 방문자 브라우저 내장 음성을 사용하므로 러시아어 음성 품질은 방문자 환경(OS/브라우저)에 따라 다르다 — 사용자 문의 시 이 점을 설명한다.
- 배포 완료 후 이 파일(WORKORDER.md)은 저장소에 남겨 두어도 무방하나, 사용자가 원하면 삭제 커밋을 해도 된다.

## 완료 기준

- [ ] GitHub 저장소 `skazka-reader`에 코드 푸시됨
- [ ] Vercel 프로덕션 배포 성공, 공개 URL 접근 가능
- [ ] 사용자에게 URL 보고 완료
