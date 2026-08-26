# Говорящая сказка — 러시아어 동화 낭독기

러시아어 동화 텍스트를 붙여넣으면 브라우저 내장 TTS(Web Speech API)로 문장별 하이라이트와 함께 낭독해 주는 정적 웹앱입니다.

## 배포 (Vercel)

이 폴더는 정적 사이트라 빌드 설정이 필요 없습니다.

1. 이 폴더를 GitHub 저장소에 푸시
2. https://vercel.com/new 에서 저장소 Import
3. Framework Preset: **Other**, 빌드 명령·출력 디렉터리 모두 비워두고 Deploy

또는 Vercel CLI:

```bash
npm i -g vercel
cd skazka-vercel
vercel --prod
```

## 참고

- 러시아어 음성 품질은 방문자의 OS/브라우저에 따라 다릅니다 (Windows: Microsoft Irina/Dmitry, Chrome: Google русский).
- 저장 목록은 방문자 브라우저의 localStorage에 보관됩니다.
