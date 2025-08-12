-- ========================================
-- 치과 가격비교 서비스 데이터베이스 스키마
-- ========================================

-- 1. 지역 정보 테이블
CREATE TABLE regions (
    id SERIAL PRIMARY KEY,
    sido VARCHAR(50) NOT NULL,           -- 시/도 (예: 울산광역시)
    sigungu VARCHAR(50),                 -- 시/군/구 (예: 남구)
    eup_myeon_dong VARCHAR(50),          -- 읍/면/동 (예: 달동)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. 의료기관 기본 정보
CREATE TABLE hospitals (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,          -- 의료기관명
    type VARCHAR(50),                    -- 의료기관 규모 (치과의원, 치과병원 등)
    region_id INTEGER REFERENCES regions(id),
    address TEXT,                        -- 상세 주소
    phone VARCHAR(20),                   -- 전화번호
    latitude DECIMAL(10, 8),            -- 위도
    longitude DECIMAL(11, 8),           -- 경도
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- 인덱스
    UNIQUE(name, address)               -- 중복 방지
);

-- 3. 의료진 정보
CREATE TABLE medical_staff (
    id SERIAL PRIMARY KEY,
    hospital_id INTEGER REFERENCES hospitals(id),
    total_doctors INTEGER DEFAULT 0,     -- 총 의사 수
    general_doctors INTEGER DEFAULT 0,   -- 일반의
    specialists INTEGER DEFAULT 0,       -- 전문의
    dentists INTEGER DEFAULT 1,         -- 치과의사
    korean_medicine INTEGER DEFAULT 0,   -- 한의사
    specialties TEXT[],                 -- 전문과목 배열
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. 진료 장비 정보
CREATE TABLE medical_equipment (
    id SERIAL PRIMARY KEY,
    hospital_id INTEGER REFERENCES hospitals(id),
    equipment_type VARCHAR(100),         -- 장비 유형 (CT, MRI, 콘빔CT 등)
    count INTEGER DEFAULT 0,            -- 보유 개수
    specifications TEXT,                -- 상세 사양
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 5. 치료 카테고리 (고정 데이터)
CREATE TABLE treatment_categories (
    id SERIAL PRIMARY KEY,
    main_category VARCHAR(100),          -- 주 카테고리 (치과 처치·수술료, 치과의 보철료)
    sub_category VARCHAR(100),           -- 하위 카테고리 (치과임플란트, 크라운 등)
    detail_category VARCHAR(100),        -- 세부 카테고리 (PFM, Gold, Metal 등)
    description TEXT,                    -- 설명
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 6. 가격 정보 (핵심 테이블)
CREATE TABLE price_data (
    id SERIAL PRIMARY KEY,
    hospital_id INTEGER REFERENCES hospitals(id),
    treatment_category_id INTEGER REFERENCES treatment_categories(id),
    
    -- 병원 가격 정보
    hospital_price INTEGER,             -- 해당 병원 가격
    price_note TEXT,                    -- 특이사항
    
    -- 지역 비교 정보
    regional_min_price INTEGER,         -- 지역 최저가
    regional_max_price INTEGER,         -- 지역 최고가
    regional_median_price INTEGER,      -- 지역 중간가격
    
    -- 메타 정보
    data_collection_date DATE,          -- 데이터 수집일
    is_latest BOOLEAN DEFAULT TRUE,     -- 최신 데이터 여부
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ========================================
-- 인덱스 생성 (성능 최적화)
-- ========================================

-- 지역별 검색 최적화
CREATE INDEX idx_hospitals_region ON hospitals(region_id);
CREATE INDEX idx_hospitals_location ON hospitals(latitude, longitude);

-- 가격 검색 최적화
CREATE INDEX idx_price_hospital ON price_data(hospital_id);
CREATE INDEX idx_price_treatment ON price_data(treatment_category_id);
CREATE INDEX idx_price_amount ON price_data(hospital_price);
CREATE INDEX idx_price_latest ON price_data(is_latest) WHERE is_latest = TRUE;

-- 텍스트 검색 최적화 (PostgreSQL)
CREATE INDEX idx_hospitals_name_search ON hospitals USING gin(to_tsvector('korean', name));

-- ========================================
-- 기본 데이터 입력
-- ========================================

-- 지역 정보 입력
INSERT INTO regions (sido, sigungu) VALUES 
('울산광역시', '남구'),
('울산광역시', '북구'),
('울산광역시', '동구'),
('울산광역시', '울주군'),
('서울특별시', '강남구'),
('서울특별시', '서초구'),
('부산광역시', '해운대구');

-- 치료 카테고리 입력
INSERT INTO treatment_categories (main_category, sub_category, detail_category) VALUES 
('치과의 보철료', '치과임플란트(1치당)', 'Metal'),
('치과의 보철료', '치과임플란트(1치당)', 'Gold'),
('치과의 보철료', '치과임플란트(1치당)', 'PFM'),
('치과의 보철료', '치과임플란트(1치당)', 'PFG'),
('치과의 보철료', '치과임플란트(1치당)', '올세라믹'),
('치과의 보철료', '치과임플란트(1치당)', 'Zirconia'),
('치과의 보철료', '치과임플란트(1치당)', '기타'),
('치과의 보철료', '크라운', 'Metal'),
('치과의 보철료', '크라운', 'Gold'),
('치과의 보철료', '크라운', 'PFM'),
('치과의 보철료', '크라운', 'PFG'),
('치과의 보철료', '크라운', '올세라믹'),
('치과의 보철료', '크라운', 'Zirconia'),
('치과의 보철료', '크라운', '기타');

-- ========================================
-- 유용한 뷰 (View) 생성
-- ========================================

-- 1. 최신 가격 정보 뷰
CREATE VIEW latest_prices AS
SELECT 
    h.id as hospital_id,
    h.name as hospital_name,
    h.type as hospital_type,
    h.address,
    h.phone,
    r.sido,
    r.sigungu,
    tc.main_category,
    tc.sub_category,
    tc.detail_category,
    pd.hospital_price,
    pd.regional_median_price,
    pd.price_note,
    pd.data_collection_date,
    -- 지역 평균 대비 비교
    CASE 
        WHEN pd.hospital_price < pd.regional_median_price THEN '평균보다 저렴'
        WHEN pd.hospital_price > pd.regional_median_price THEN '평균보다 비싸다'
        ELSE '평균 수준'
    END as price_comparison
FROM hospitals h
JOIN regions r ON h.region_id = r.id
JOIN price_data pd ON h.id = pd.hospital_id
JOIN treatment_categories tc ON pd.treatment_category_id = tc.id
WHERE pd.is_latest = TRUE;

-- 2. 지역별 가격 통계 뷰
CREATE VIEW regional_price_stats AS
SELECT 
    r.sido,
    r.sigungu,
    tc.sub_category,
    tc.detail_category,
    COUNT(*) as hospital_count,
    MIN(pd.hospital_price) as min_price,
    MAX(pd.hospital_price) as max_price,
    AVG(pd.hospital_price)::INTEGER as avg_price,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY pd.hospital_price)::INTEGER as median_price
FROM price_data pd
JOIN hospitals h ON pd.hospital_id = h.id
JOIN regions r ON h.region_id = r.id
JOIN treatment_categories tc ON pd.treatment_category_id = tc.id
WHERE pd.is_latest = TRUE
GROUP BY r.sido, r.sigungu, tc.sub_category, tc.detail_category;

-- ========================================
-- 유용한 쿼리 함수들
-- ========================================

-- 1. 특정 지역의 특정 치료 가격 조회
CREATE OR REPLACE FUNCTION get_prices_by_region_and_treatment(
    region_name VARCHAR,
    treatment_type VARCHAR
)
RETURNS TABLE (
    hospital_name VARCHAR,
    price INTEGER,
    phone VARCHAR,
    address TEXT,
    price_vs_median TEXT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        lp.hospital_name::VARCHAR,
        lp.hospital_price,
        lp.phone::VARCHAR,
        lp.address,
        lp.price_comparison::TEXT
    FROM latest_prices lp
    WHERE lp.sigungu = region_name 
      AND lp.detail_category = treatment_type
    ORDER BY lp.hospital_price ASC;
END;
$$ LANGUAGE plpgsql;

-- 2. 반경 내 병원 검색 (PostGIS 사용시)
CREATE OR REPLACE FUNCTION get_hospitals_within_radius(
    center_lat DECIMAL,
    center_lng DECIMAL,
    radius_km INTEGER
)
RETURNS TABLE (
    hospital_name VARCHAR,
    distance_km DECIMAL,
    price INTEGER,
    phone VARCHAR
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        h.name::VARCHAR,
        (ST_Distance(
            ST_Point(h.longitude, h.latitude)::geography,
            ST_Point(center_lng, center_lat)::geography
        ) / 1000)::DECIMAL as distance_km,
        pd.hospital_price,
        h.phone::VARCHAR
    FROM hospitals h
    JOIN price_data pd ON h.id = pd.hospital_id
    WHERE ST_DWithin(
        ST_Point(h.longitude, h.latitude)::geography,
        ST_Point(center_lng, center_lat)::geography,
        radius_km * 1000
    )
    AND pd.is_latest = TRUE
    ORDER BY distance_km ASC;
END;
$$ LANGUAGE plpgsql;

-- ========================================
-- 데이터 무결성 제약조건
-- ========================================

-- 가격은 0보다 커야 함
ALTER TABLE price_data ADD CONSTRAINT price_positive 
CHECK (hospital_price > 0);

-- 위도 경도 범위 제한 (한국 영역)
ALTER TABLE hospitals ADD CONSTRAINT lat_range 
CHECK (latitude BETWEEN 33.0 AND 43.0);

ALTER TABLE hospitals ADD CONSTRAINT lng_range 
CHECK (longitude BETWEEN 124.0 AND 132.0);

-- ========================================
-- 트리거 (자동 업데이트)
-- ========================================

-- updated_at 자동 갱신 함수
CREATE OR REPLACE FUNCTION update_modified_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- 트리거 적용
CREATE TRIGGER update_hospitals_modtime 
BEFORE UPDATE ON hospitals 
FOR EACH ROW EXECUTE FUNCTION update_modified_column();

CREATE TRIGGER update_price_data_modtime 
BEFORE UPDATE ON price_data 
FOR EACH ROW EXECUTE FUNCTION update_modified_column();

-- ========================================
-- 샘플 데이터 입력 예시
-- ========================================

-- 샘플 병원 데이터
INSERT INTO hospitals (name, type, region_id, address, phone, latitude, longitude) VALUES 
('e-플랜트치과의원', '치과의원', 1, '울산광역시 남구 삼산로108번길 4, 2~4층 (달동)', '052-267-5882', 35.5384, 129.3114);

-- 샘플 가격 데이터
INSERT INTO price_data (hospital_id, treatment_category_id, hospital_price, regional_median_price, data_collection_date) VALUES 
(1, 3, 1000000, 1200000, CURRENT_DATE);

-- ========================================
-- 성능 모니터링 쿼리
-- ========================================

-- 1. 가장 많이 조회되는 치료 유형
SELECT 
    tc.detail_category,
    COUNT(*) as search_count
FROM price_data pd
JOIN treatment_categories tc ON pd.treatment_category_id = tc.id
GROUP BY tc.detail_category
ORDER BY search_count DESC;

-- 2. 지역별 병원 수
SELECT 
    r.sido,
    r.sigungu,
    COUNT(h.id) as hospital_count
FROM regions r
LEFT JOIN hospitals h ON r.id = h.region_id
GROUP BY r.sido, r.sigungu
ORDER BY hospital_count DESC;