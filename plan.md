# HIRA 비급여 진료비용 크롤링 가이드

## 🚀 프로젝트 개요

건강보험심사평가원(HIRA)의 비급여 진료비용 정보를 자동으로 수집하는 크롤링 스크립트입니다.

## 📊 수집 가능한 데이터 구조

### 1. 기본 의료기관 정보
- ✅ 의료기관명
- ✅ 의료기관 규모 (치과의원/치과병원 등)
- ✅ 소재지 (구 단위)

### 2. 상세 가격정보 (세부 버튼)
- ✅ 치료별 구체적 가격 (예: 임플란트 PFM 1,000,000원)
- ✅ 지역 동일규모 대비 가격 (중간가격 1,200,000원)
- ✅ 가격 범위 (최저~최고)
- ✅ 특이사항 (추가 정보)

### 3. 성능 최적화
- 병렬 처리보다는 순차 처리 권장 (사이트 부하 방지)
- 대용량 데이터 수집 시 중간 저장 권장
- 메모리 사용량 모니터링 필요

## 🔧 고급 설정

### 1. 로깅 레벨 조정
```python
import logging
logging.basicConfig(level=logging.DEBUG)  # 상세 로그
# 또는
logging.basicConfig(level=logging.WARNING)  # 경고만
```

### 2. 브라우저 옵션
```python
# 헤드리스 모드 (화면 없음)
crawler = HIRACrawler(headless=True)

# 브라우저 화면 보기 (디버깅용)
crawler = HIRACrawler(headless=False)
```

### 3. 타임아웃 설정
```python
# 페이지 로드 대기시간 조정
self.page.set_default_timeout(60000)  # 60초
```

## 📈 확장 가능성

### 1. 다른 진료과목 추가
```python
# 한방, MRI, 초음파 등
await crawler.select_category("한방")
await crawler.select_category("MRI")
```

### 2. 전국 데이터 수집
```python
regions = ["서울", "부산", "인천", "대구", "광주", "대전", "울산", "경기", "강원", "충북"]
for region in regions:
    await crawler.select_region(region)
    await crawler.crawl_all_pages()
```

### 3. 정기 업데이트 스케줄링
```python
import schedule
import time

def daily_crawl():
    asyncio.run(main())

schedule.every().day.at("02:00").do(daily_crawl)

while True:
    schedule.run_pending()
    time.sleep(1)
```

## 🐛 트러블슈팅

### 1. 브라우저 설치 오류
```bash
# Playwright 재설치
pip uninstall playwright
pip install playwright
playwright install chromium
```

### 2. 팝업 처리 실패
- 사이트 구조 변경 시 셀렉터 수정 필요
- 대기시간 조정: `await asyncio.sleep(3)`

### 3. 메모리 부족
- 배치 크기 줄이기: `max_pages=10`
- 중간 저장: 100개마다 파일 저장

### 4. 네트워크 오류
```python
# 재시도 로직 추가
for attempt in range(3):
    try:
        await self.page.goto(url)
        break
    except Exception as e:
        if attempt == 2:
            raise e
        await asyncio.sleep(5)
```

## 📊 데이터 활용 예시

### 1. 가격 분석
```python
import pandas as pd
import matplotlib.pyplot as plt

# CSV 로드
df = pd.read_csv('hira_dental_data.csv')

# 지역별 평균 가격
regional_avg = df.groupby('location')['hospital_price'].mean()
regional_avg.plot(kind='bar')
plt.show()
```

### 2. 지도 시각화
```python
import folium

# 주소를 좌표로 변환 (Geocoding 필요)
# 지도에 병원 위치 표시
map_center = folium.Map(location=[35.5384, 129.3114])
```

### 3. 대시보드 구축
```python
import streamlit as st

# Streamlit 웹앱으로 데이터 시각화
st.title("치과 가격 비교 대시보드")
st.dataframe(df)
```

## 🔮 향후 개발 계획

### Phase 1: 기본 크롤링 ✅
- [x] 울산 지역 임플란트 PFM 데이터 수집
- [x] 가격정보 + 기관정보 통합 수집
- [x] JSON/CSV 출력

### Phase 2: 확장 (진행 예정)
- [ ] 전국 모든 지역 지원
- [ ] 모든 치과 진료 항목 지원
- [ ] 실시간 가격 변동 모니터링

### Phase 3: 고도화 (향후 계획)
- [ ] 웹 대시보드 구축
- [ ] 가격 예측 AI 모델
- [ ] 모바일 앱 연동

## 📞 지원 및 문의

### 이슈 해결
1. 로그 파일 확인: `hira_crawler_YYYYMMDD_HHMMSS.log`
2. 브라우저 헤드리스 모드 해제: `headless=False`
3. 네트워크 상태 확인

### 기여 방법
- 버그 리포트
- 새로운 기능 제안
- 코드 개선 PR

---

**⚡ Quick Start:**
```bash
git clone [repository]
cd hira-crawler
pip install -r requirements.txt
playwright install chromium
python hira_crawler.py
```

**🎯 목표:** 우리동네 치과 가격비교 서비스의 완벽한 데이터 소스 구축! 기관정보 (기관 버튼)
- ✅ **상세 주소** (도로명 주소)
- ✅ **전화번호**
- ✅ **의료진 정보** (원장 등)
- ✅ **진료 장비 정보**

### 4. 추가 분석 가능 데이터
- ✅ 페이지네이션을 통한 대량 데이터 수집
- ✅ 지역별/규모별 가격 비교 통계
- ✅ 치료 항목별 세분화 데이터

## 🛠 설치 및 설정

### 1. 필수 패키지 설치

```bash
# Python 패키지 설치
pip install playwright asyncio

# Playwright 브라우저 설치
playwright install chromium
```

### 2. requirements.txt
```
playwright>=1.40.0
asyncio
```

## ⚙️ 설정 옵션

### 크롤링 대상 설정

```python
# 지역 선택
await crawler.select_region("울산")  # 서울, 부산, 인천, 대구, 광주, 대전, 울산, 경기, 강원, 충북 등

# 치과 카테고리 선택
await crawler.select_dental_category("PFM")  # PFM, Metal, Gold, 올세라믹, Zirconia 등
```

### 크롤링 범위 설정

```python
# 전체 페이지 크롤링
await crawler.crawl_all_pages()

# 특정 페이지 수만 크롤링 (테스트용)
await crawler.crawl_all_pages(max_pages=5)
```

## 🚀 실행 방법

### 1. 기본 실행
```bash
python hira_crawler.py
```

### 2. 커스터마이징 실행 예제

```python
import asyncio
from hira_crawler import HIRACrawler

async def custom_crawl():
    crawler = HIRACrawler(headless=False)  # 브라우저 화면 보기
    
    try:
        await crawler.initialize_browser()
        await crawler.navigate_to_site()
        
        # 서울 지역, 임플란트 전체 카테고리
        await crawler.select_region("서울")
        await crawler.select_dental_category("임플란트전체")
        
        # 전체 페이지 크롤링
        await crawler.crawl_all_pages()
        
        # 데이터 저장
        crawler.save_to_json("seoul_implant_data.json")
        crawler.save_to_csv("seoul_implant_data.csv")
        
    finally:
        await crawler.close_browser()

if __name__ == "__main__":
    asyncio.run(custom_crawl())
```

## 📁 출력 파일 형식

### JSON 파일 구조
```json
[
  {
    "hospital_name": "e-플랜트치과의원",
    "hospital_type": "치과의원",
    "location": "울산 울산남구",
    "price_info": {
      "hospital_price": {
        "category": "임플란트 크라운",
        "price": "1,000,000",
        "note": ""
      },
      "regional_comparison": {
        "hospital_price_range": "1,000,000 ~ 1,000,000",
        "regional_median": "1,200,000"
      }
    },
    "institution_info": {
      "address": "울산광역시 남구 삼산로108번길 4, 2~4층 (달동)",
      "phone": "052-267-5882",
      "doctors": "총 1명(의사 0, 치과의사 1, 한의사 0)",
      "equipment": {
        "콘빔CT": "1"
      }
    }
  }
]
```

### CSV 파일 구조
```csv
hospital_name,hospital_type,location,price_category,hospital_price,price_note,hospital_price_range,regional_median,address,phone,doctors
e-플랜트치과의원,치과의원,울산 울산남구,임플란트 크라운,1000000,,1000000 ~ 1000000,1200000,울산광역시 남구 삼산로108번길 4, 2~4층 (달동),052-267-5882,총 1명(의사 0, 치과의사 1, 한의사 0)
```

## ⚠️ 주의사항

### 1. 법적 고려사항
- 이 데이터는 **공개 정보**이지만, 상업적 이용 시 의료법 위반 가능성 있음
- HIRA 공지: "영리적 목적의 환자유인·알선 및 불법광고 등에 활용되는 경우 의료법에 따른 처벌 대상"

### 2. 기술적 제약
- 요청 간격: 1초 (너무 빠르면 차단 가능성)
- 세션 유지: 장시간 크롤링 시 세션 만료 가능
- 에러 처리: 네트워크 오류 시 자동 재시도 없음

