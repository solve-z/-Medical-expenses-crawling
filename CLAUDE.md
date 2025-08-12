# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

건강보험심사평가원(HIRA)의 비급여 진료비용 데이터를 수집하여 치과 가격비교 서비스를 구축하는 웹 크롤링 프로젝트입니다.

## 프로젝트 구조

### 데이터 수집 전략
- **타겟 사이트**: HIRA 비급여 진료비용 포털
- **기술 스택**: Python + Playwright (브라우저 자동화)
- **처리 방식**: 사이트 부하 방지를 위해 순차 처리 권장
- **데이터 저장**: SQLite (프로토타입) → Supabase/PostgreSQL (프로덕션) 단계적 접근

### 수집 데이터 구조
1. **기본 의료기관 정보**: 의료기관명, 규모, 소재지
2. **상세 가격정보**: 치료별 가격, 지역 비교, 가격 범위, 특이사항
3. **기관정보**: 상세 주소, 전화번호, 의료진 정보, 진료 장비

### 데이터베이스 스키마
- `hospitals`: 기본 병원 정보 및 지리적 데이터
- `regions`: 행정구역 정보 (시도/시군구/읍면동)
- `treatment_categories`: 표준화된 치료 유형 (PFM, Metal, Gold 등)
- `price_data`: 핵심 가격 정보 및 지역 비교 데이터
- `medical_staff`: 의료진 정보
- `medical_equipment`: 보유 장비 정보 (CT, MRI 등)

## 주요 개발 명령어

### 설치 및 설정
```bash
# 필수 패키지 설치
pip install playwright asyncio

# 브라우저 설치
playwright install chromium

# 프로덕션 데이터베이스용
pip install psycopg2 redis
```

### 크롤러 실행
```bash
# 기본 실행
python hira_crawler.py

# 디버깅 모드 (브라우저 화면 보기)
python hira_crawler.py --headless=false

# 특정 지역 및 치료 항목
python hira_crawler.py --region="울산" --treatment="PFM"
```

### 데이터베이스 작업
```bash
# SQLite 데이터베이스 초기화
python -c "from data_manager import HospitalDataManager; HospitalDataManager().init_database()"

# PostgreSQL 마이그레이션 실행
psql -d hospital_db -f storeSQL.sql

# 데이터 내보내기
python export_data.py --format=csv --output=dental_prices.csv
```

## 개발 단계

### 1단계: MVP (SQLite)
- 로컬 SQLite 데이터베이스로 프로토타입 구축
- 단일 지역 크롤링 (테스트용으로 울산 권장)
- 기본 CSV/JSON 내보내기 기능
- 비용: $0, 복잡도: ⭐

### 2단계: 베타 (Supabase/PostgreSQL)  
- 클라우드 기반 PostgreSQL 데이터베이스
- 다중 지역 지원
- 실시간 데이터 업데이트
- 비용: $20-50/월, 복잡도: ⭐⭐⭐

### 3단계: 프로덕션
- 캐싱(Redis)을 포함한 분산 아키텍처
- 지리적 검색 기능 (PostGIS)
- 자동화된 모니터링 및 백업
- 비용: $100-300/월, 복잡도: ⭐⭐⭐⭐⭐

## 핵심 구현 가이드라인

### 크롤러 설정
- **요청 간격**: 요청 사이 최소 1초 대기
- **세션 관리**: 장시간 크롤링 시 세션 타임아웃 처리
- **오류 처리**: 네트워크 실패 시 재시도 로직 (지수 백오프로 3회 시도)
- **데이터 검증**: 가격 형식 확인 및 특수 문자 처리

### 데이터 처리
- **배치 크기**: 메모리 관리를 위해 100개씩 처리
- **중간 저장**: 대량 데이터셋의 경우 100개마다 진행상황 저장
- **가격 파싱**: 쉼표와 '원' 접미사 제거, 정수로 변환
- **주소 지오코딩**: 좌표 변환을 위해 카카오 API 사용

### 성능 최적화
- **캐싱**: 자주 접근하는 데이터에 Redis 캐싱 구현
- **인덱싱**: hospital_price, region_id, treatment_category_id에 인덱스 생성
- **전문 검색**: 한국어 병원명 검색을 위해 PostgreSQL GIN 인덱스 사용

## 보안 및 법적 고려사항

- **사용 규정 준수**: 공개 데이터이지만 상업적 이용 시 의료법 위반 가능성
- **속도 제한**: 사이트 속도 제한 준수로 IP 차단 방지
- **데이터 프라이버시**: 민감 정보 (전화번호, 주소) 암호화
- **법적 고지**: HIRA에서 불법 광고 목적 사용 시 처벌 경고

## 모니터링 및 유지보수

### 일상 운영
```bash
# 정기 업데이트 (새벽 2시 실행)
python daily_update.py

# 상태 점검
python health_check.py

# 데이터베이스 백업
pg_dump hospital_db > backup_$(date +%Y%m%d).sql
```

### 로그 분석
- **로그 위치**: `hira_crawler_YYYYMMDD_HHMMSS.log`
- **디버그 모드**: `logging.basicConfig(level=logging.DEBUG)` 설정
- **네트워크 이슈**: 429(속도 제한) 또는 503(서비스 불가) 오류 확인

## 테스트 전략

- **단위 테스트**: 개별 크롤러 메서드 및 데이터 파서 테스트
- **통합 테스트**: 엔드투엔드 데이터 수집 워크플로 테스트
- **성능 테스트**: 전체 크롤링 중 메모리 사용량 2GB 미만 확인
- **데이터 검증**: 수집된 가격을 수동 spot-check와 비교

## 향후 확장 계획

- **범위 확대**: 모든 치과 진료 항목 및 전국 지역 지원
- **실시간 모니터링**: 가격 변동 및 시장 트렌드 추적
- **시각화**: Streamlit 등을 사용한 대시보드 구축
- **API 개발**: 외부 연동을 위한 RESTful API
- **모바일 지원**: 모바일 가격비교를 위한 반응형 디자인

## 문제 해결

### 일반적인 문제들
- **브라우저 설치**: 자동화 실패 시 `playwright install chromium` 실행
- **팝업 처리**: 사이트 구조 변경 시 셀렉터 업데이트
- **메모리 문제**: 배치 크기 줄이고 가비지 컬렉션 활성화
- **세션 타임아웃**: 장시간 크롤링을 위한 세션 새로고침 로직 구현 

답변들은 한글로작성해줘