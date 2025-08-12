# 🗄️ 데이터 저장 전략 가이드

## 📊 예상 데이터 규모

### 전국 치과 데이터 추정
- **전체 치과의원**: 약 17,000개
- **치과병원**: 약 300개
- **총 의료기관**: ~17,300개

### 진료 항목별 데이터
- **임플란트**: 7개 타입 (Metal, Gold, PFM, PFG, 올세라믹, Zirconia, 기타)
- **크라운**: 7개 타입
- **인레이/온레이**: 8개 타입
- **기타 치과 진료**: 20+ 항목
- **총 예상 레코드**: 17,300 × 40 = **약 692,000개**

### 데이터 크기 추정
```
단일 레코드 크기: ~2KB (JSON)
전체 데이터: 692,000 × 2KB = ~1.4GB
월간 증가량: ~10MB (가격 변동 데이터)
```

## 🏗️ 단계별 저장 전략

### Phase 1: MVP/프로토타입 (0-1개월)
```
📂 로컬 개발
└── SQLite + 파일 저장
    ├── 비용: $0
    ├── 복잡도: ⭐
    └── 확장성: ⭐⭐
```

**추천 구조:**
```python
import sqlite3
import json

# SQLite 스키마
CREATE TABLE hospitals (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    type TEXT,
    address TEXT,
    phone TEXT,
    location_lat REAL,
    location_lng REAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE price_data (
    id INTEGER PRIMARY KEY,
    hospital_id INTEGER,
    treatment_type TEXT,
    price INTEGER,
    regional_median INTEGER,
    last_updated TIMESTAMP,
    FOREIGN KEY (hospital_id) REFERENCES hospitals(id)
);
```

### Phase 2: 베타 서비스 (1-6개월)
```
☁️ 클라우드 기본
└── PostgreSQL + Object Storage
    ├── 비용: $20-50/월
    ├── 복잡도: ⭐⭐⭐
    └── 확장성: ⭐⭐⭐⭐
```

**추천 스택:**
- **DB**: Supabase (PostgreSQL) - $25/월
- **파일**: AWS S3/CloudFlare R2 - $5/월
- **배포**: Vercel/Netlify - 무료

### Phase 3: 프로덕션 (6개월+)
```
🚀 고성능 클라우드
└── 분산 DB + CDN + 캐싱
    ├── 비용: $100-300/월
    ├── 복잡도: ⭐⭐⭐⭐⭐
    └── 확장성: ⭐⭐⭐⭐⭐
```

## 💰 구체적 비용 분석

### 1. 무료/저비용 옵션 (MVP)

#### Option A: Supabase (추천 ⭐⭐⭐⭐⭐)
```yaml
플랜: Pro ($25/월)
포함사항:
  - PostgreSQL 8GB
  - 100GB 대역폭
  - 실시간 구독
  - Auth 내장
  - 자동 백업
장점: 개발 속도 빠름, 확장 용이
단점: 벤더 종속성
```

#### Option B: PlanetScale (MySQL)
```yaml
플랜: Scaler ($39/월)
포함사항:
  - MySQL 호환
  - 브랜치 기능
  - 무제한 연결
장점: Git 같은 DB 관리
단점: PostgreSQL 대비 GIS 기능 제한
```

#### Option C: Firebase/Firestore
```yaml
플랜: Blaze (사용량 기반)
예상 비용: $20-40/월
장점: NoSQL, 실시간, Google 통합
단점: 복잡한 쿼리 제한
```

### 2. 자체 호스팅 옵션

#### Option D: DigitalOcean Droplet
```yaml
플랜: $24/월 (4GB RAM)
설치: PostgreSQL + Redis
장점: 완전한 제어권
단점: 서버 관리 필요
```

#### Option E: AWS RDS
```yaml
플랜: db.t3.micro ($15/월)
추가: S3 ($5/월)
장점: 관리형 서비스
단점: 복잡한 요금제
```

## 🎯 단계별 구현 가이드

### Step 1: SQLite 프로토타입 (즉시 시작)

```python
import sqlite3
import json
from datetime import datetime

class HospitalDataManager:
    def __init__(self, db_path="hospital_data.db"):
        self.db_path = db_path
        self.init_database()
    
    def init_database(self):
        with sqlite3.connect(self.db_path) as conn:
            conn.execute('''
                CREATE TABLE IF NOT EXISTS hospitals (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    name TEXT NOT NULL,
                    type TEXT,
                    address TEXT,
                    phone TEXT,
                    location TEXT,
                    latitude REAL,
                    longitude REAL,
                    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            ''')
            
            conn.execute('''
                CREATE TABLE IF NOT EXISTS treatments (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    hospital_id INTEGER,
                    category TEXT,
                    treatment_name TEXT,
                    price INTEGER,
                    regional_median INTEGER,
                    price_range TEXT,
                    notes TEXT,
                    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                    FOREIGN KEY (hospital_id) REFERENCES hospitals(id)
                )
            ''')
    
    def save_hospital_data(self, data):
        with sqlite3.connect(self.db_path) as conn:
            # 병원 정보 저장
            cursor = conn.execute('''
                INSERT INTO hospitals (name, type, address, phone, location)
                VALUES (?, ?, ?, ?, ?)
            ''', (
                data['hospital_name'],
                data['hospital_type'],
                data['institution_info'].get('address', ''),
                data['institution_info'].get('phone', ''),
                data['location']
            ))
            
            hospital_id = cursor.lastrowid
            
            # 가격 정보 저장
            price_info = data.get('price_info', {})
            if price_info:
                conn.execute('''
                    INSERT INTO treatments (hospital_id, treatment_name, price, regional_median)
                    VALUES (?, ?, ?, ?)
                ''', (
                    hospital_id,
                    price_info.get('hospital_price', {}).get('category', ''),
                    self.parse_price(price_info.get('hospital_price', {}).get('price', '')),
                    self.parse_price(price_info.get('regional_comparison', {}).get('regional_median', ''))
                ))
    
    def parse_price(self, price_str):
        """가격 문자열을 숫자로 변환"""
        if not price_str:
            return 0
        return int(price_str.replace(',', '').replace('원', ''))
```

### Step 2: Supabase 마이그레이션 (1-2주 후)

```sql
-- Supabase에서 실행할 SQL
CREATE TABLE hospitals (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    name TEXT NOT NULL,
    type TEXT,
    address TEXT,
    phone TEXT,
    location TEXT,
    coordinates GEOGRAPHY(POINT),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE treatments (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    hospital_id UUID REFERENCES hospitals(id),
    category TEXT,
    treatment_name TEXT,
    price INTEGER,
    regional_median INTEGER,
    price_range TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 지역별 검색을 위한 인덱스
CREATE INDEX idx_hospitals_location ON hospitals USING GIN(coordinates);
CREATE INDEX idx_treatments_price ON treatments(price);
CREATE INDEX idx_hospitals_name ON hospitals USING GIN(to_tsvector('korean', name));
```

### Step 3: 성능 최적화 (3개월 후)

```python
# Redis 캐싱 추가
import redis
import json

class CachedDataManager:
    def __init__(self):
        self.redis_client = redis.Redis(host='localhost', port=6379, db=0)
        self.cache_timeout = 3600  # 1시간
    
    def get_regional_prices(self, region, treatment_type):
        cache_key = f"prices:{region}:{treatment_type}"
        cached_data = self.redis_client.get(cache_key)
        
        if cached_data:
            return json.loads(cached_data)
        
        # DB에서 조회
        data = self.query_database(region, treatment_type)
        
        # 캐시에 저장
        self.redis_client.setex(
            cache_key, 
            self.cache_timeout, 
            json.dumps(data)
        )
        
        return data
```

## 📍 지리적 데이터 처리

### 주소 → 좌표 변환
```python
import requests

def geocode_address(address):
    """카카오 API를 사용한 지오코딩"""
    url = "https://dapi.kakao.com/v2/local/search/address.json"
    headers = {"Authorization": "KakaoAK YOUR_API_KEY"}
    
    response = requests.get(url, headers=headers, params={"query": address})
    data = response.json()
    
    if data.get('documents'):
        location = data['documents'][0]
        return float(location['y']), float(location['x'])  # lat, lng
    
    return None, None
```

### PostGIS 활용 (고급)
```sql
-- 반경 5km 내 병원 검색
SELECT h.name, h.address, 
       ST_Distance(h.coordinates, ST_Point(127.0276, 37.4979)::geography) as distance
FROM hospitals h
WHERE ST_DWithin(h.coordinates, ST_Point(127.0276, 37.4979)::geography, 5000)
ORDER BY distance;
```

## 🔄 데이터 업데이트 전략

### 1. 배치 업데이트 (권장)
```python
import schedule
import time

def daily_update():
    """매일 새벽 2시 데이터 업데이트"""
    crawler = HIRACrawler()
    # 변경된 데이터만 업데이트
    crawler.update_changed_data()

schedule.every().day.at("02:00").do(daily_update)
```

### 2. 점진적 업데이트
```python
def incremental_update():
    """지역별로 순차 업데이트"""
    regions = ["서울", "부산", "대구", "인천", "광주", "대전", "울산"]
    
    for region in regions:
        crawler.update_region(region)
        time.sleep(300)  # 5분 대기
```

## 🚨 백업 및 보안

### 자동 백업
```bash
#!/bin/bash
# daily_backup.sh
DATE=$(date +%Y%m%d)
pg_dump hospital_db > "backup_$DATE.sql"
aws s3 cp "backup_$DATE.sql" s3://my-backup-bucket/
```

### 데이터 암호화
```python
from cryptography.fernet import Fernet

class SecureDataManager:
    def __init__(self):
        self.key = Fernet.generate_key()
        self.cipher = Fernet(self.key)
    
    def encrypt_sensitive_data(self, data):
        """전화번호 등 민감 정보 암호화"""
        return self.cipher.encrypt(data.encode()).decode()
```

## 💡 최종 추천

### 🏆 1단계: SQLite (지금 바로)
- 개발 속도 최우선
- 로컬 테스트 완료
- 비용: $0

### 🚀 2단계: Supabase (2주 후)
- 가장 빠른 클라우드 마이그레이션
- 실시간 기능 내장
- 비용: $25/월

### ⚡ 3단계: 최적화 (필요시)
- Redis 캐싱 추가
- CDN 도입
- 모니터링 구축

**지금 당장 시작하세요! SQLite로 프로토타입을 만들고, 나중에 확장하는 것이 가장 현실적인 접근법입니다.** 🎯