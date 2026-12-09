# 우체국물류지원단 물류노동조합 온라인 성명서

**현장 기간제 배제한 공무직 채용을 강력히 규탄한다** (2026년 12월 10일)

정적 HTML/CSS 사이트로 구성되어 있어 별도 빌드 과정 없이 Vercel에 바로 배포할 수 있습니다.

## Vercel 배포 방법

### 방법 1: Vercel CLI로 바로 배포
```bash
npx vercel --prod
```
*(최초 실행 시 브라우저에서 Vercel 로그인 후 프로젝트명만 확인하면 즉시 배포됩니다.)*

### 방법 2: GitHub 연동 배포
1. 이 폴더를 GitHub 저장소에 푸시합니다.
2. [Vercel 대시보드](https://vercel.com/new)에서 해당 저장소를 Import 합니다.
3. **Framework Preset**을 `Other`(기본값)로 두고 **Deploy**를 클릭하면 완료됩니다.

## 폴더 구조
- `index.html`: 성명서 본문, 온라인 설문 링크, Open Graph(카카오톡 공유 미리보기) 메타데이터
- `styles.css`: 반응형(모바일·데스크톱) 스타일시트 및 인쇄용 스타일
- `vercel.json`: 정적 자산 캐싱 및 보안 헤더 설정
- `assets/`: 조합 벡터 로고(`union-logo.svg`), 하단 슬로건(`slogan_left.png`, `slogan_right.png`), SNS 공유 썸네일(`og-image.png`)
