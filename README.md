# 🏠 서울시 동별 · 주택유형별 평균 전세가 조회 웹 애플리케이션 (`seoul_rent`)

2026년 서울시 부동산 실거래가 데이터 기반으로 **행정동(법정동)** 및 **주택유형(아파트, 연립다세대, 오피스텔, 단독다가구)**을 선택하면 평균 전세가, 중앙값, 가격 범위, 전용면적 및 비교 차트를 한눈에 제공하는 정적 웹 애플리케이션입니다.

---

## 🎨 주요 특징 및 디자인
- **디자인 컨셉**: 밝고 깨끗한 백그라운드(Light Mode) + 포인트 컬러 오렌지 (`#FF6B00`)
- **주요 기능**:
  - 자치구 / 행정동(법정동) / 주택유형 3단계 필터링
  - 평균 전세가 (억 원 및 만원 표시)
  - 해당 동 내 주택유형별 시세 비교 막대 차트 (Chart.js)
  - 서울시 주요 자치구별 아파트 시세 랭킹 지표
- **배포 서비스**: Cloudflare Pages (정적 웹 앱 호스팅)

---

## 📁 프로젝트 파일 구조
- `index.html`: 메인 HTML 레이아웃
- `style.css`: 오렌지 포인트 컬러 및 모던 라이트 모드 커스텀 스타일
- `app.js`: 데이터 처리, 연동 드롭다운, Chart.js 동적 렌더링 로직
- `jeonse_mean.csv`: 서울시 실거래 집계 데이터 세트

---

## ☁️ Cloudflare Pages 배포 방법
1. **GitHub Push**:
   ```bash
   git push -u origin main
   ```
2. **Cloudflare Dashboard 접속**:
   - [Cloudflare Dashboard](https://dash.cloudflare.com/) 로그인
   - **Workers & Pages** -> **Create application** -> **Pages** 탭 선택
   - **Connect to Git** 클릭 후 `seoul_rent` 리파지토리 선택
3. **Build Settings**:
   - **Framework preset**: None (Static HTML)
   - **Build command**: (비워둠)
   - **Build output directory**: `/` (루트 폴더)
4. **Save and Deploy** 클릭 시 몇 초 만에 무료 서브도메인(`https://seoul-rent.pages.dev`)으로 발행됩니다!
