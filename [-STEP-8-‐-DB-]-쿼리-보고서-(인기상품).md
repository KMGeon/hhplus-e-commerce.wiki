# 인덱스

## 1. DB 병목지점

### 1-1. 인기상품

- 요구사항 최근 3일간 00:00 - 23:59까지 최신 주문에서 많이 팔린 상품 5개를 조회를 합니다.

- 접근방식
 - 결국 일자에 따라서 조회를 처리해야 됩니다. 이때 `Date_Format(create_date, '%y-%m-%d')`을 사용하여 선행 컬럼을 수정하면 인덱스를 탈 수 없습니다. 
- 범위 조회를 위해서 경로 표기법 방식을 사용하여 처리합니다. `DatePathProvider`을 통해서 경로 표기법을 생성합니다. 25년 1월 1일부터 00000을 시작으로 하루가 지나면 00001으로 증가합니다. 

## 1. Collation 분석

### 1.1 Collation 설정 분석
```sql
ALTER TABLE orders
    MODIFY COLUMN date_path varchar(5)
        CHARACTER SET utf8mb4
        COLLATE utf8mb4_0900_ai_ci
        NOT NULL;
```

#### 구성 요소 설명
- `utf8mb4`: 4바이트 UTF-8 인코딩 (이모지, 한글, 특수문자 지원)
- `0900`: MySQL 8.0 버전의 최신 규칙셋
- `ai`: accent-insensitive (악센트 무시)
- `ci`: case-insensitive (대소문자 무시)

#### 특징
- 대소문자 구분 없이 검색 가능 (예: 'A001' = 'a001')
- 인덱스 효율성 최적화
- 일반적인 텍스트 데이터 처리에 적합

## 2. 쿼리 성능 분석

### 2.1 분석 대상 쿼리
```sql
SELECT
    oi.sku_id AS skuId,
    SUM(oi.ea) AS orderCount
FROM
    orders o
JOIN
    order_items oi ON o.order_id = oi.order_id
WHERE
    o.date_path BETWEEN '00000' AND '0002z'
GROUP BY
    oi.sku_id
ORDER BY
    SUM(oi.ea) DESC
LIMIT 5;
```

### 2.2 인덱스 개선 전/후 비교

#### 개선 전 실행 계획
- 테이블 스캔: ALL (전체 테이블 스캔)
- 스캔 행수: 99,238
- 필터링: 11.11%
- 특이사항: Using temporary; Using filesort

#### 개선 후 실행 계획
- 테이블 스캔: range (인덱스 범위 스캔)
- 스캔 행수: 25,420 (74.4% 감소)
- 필터링: 100%
- 특이사항: Using index; Using temporary; Using filesort

### 2.3 적용된 인덱스
```sql
CREATE INDEX idx_date_path_order_id ON orders (date_path, order_id);
CREATE INDEX idx_order_items_order_id ON order_items (order_id);
CREATE INDEX idx_sku_ea ON order_items (sku_id, ea);
```

## 3. 성능 개선 결과

### 3.1 주요 개선사항
1. 테이블 스캔 방식 개선
   - 전체 테이블 스캔 → 인덱스 범위 스캔
   - 데이터 접근량 74.4% 감소

2. 인덱스 최적화
   - 복합 인덱스 활용
   - 커버링 인덱스 적용

### 3.2 추가 개선 필요사항
1. 임시 테이블 생성 및 정렬 작업 최적화
2. GROUP BY, ORDER BY 연산 최적화

## 4. 추가 최적화 제안

### 4.1 단기 개선안
1. 인덱스 재구성
```sql
CREATE INDEX idx_orders_optimal ON orders (date_path, order_id, created_at);
CREATE INDEX idx_items_optimal ON order_items (sku_id, ea, order_id);
```

2. 쿼리 힌트 활용
```sql
SELECT /*+ INDEX(o idx_date_path_order_id) */
```

### 4.2 중장기 개선안
1. 테이블 파티셔닝
   - date_path 기준 파티셔닝
   - 데이터 접근 범위 최소화

2. 통계 테이블 도입
   - 주기적 집계 데이터 관리
   - 실시간성 대비 성능 최적화

## 5. 결론 및 권장사항

### 5.1 개선 효과
- 데이터 접근량 74.4% 감소
- 인덱스 활용도 향상
- 쿼리 실행 계획 최적화

### 5.2 권장사항
1. 제안된 추가 인덱스 적용 검토
2. 파티셔닝 도입 검토
3. 주기적인 쿼리 성능 모니터링 실시

### 5.3 모니터링 포인트
- 실행 계획 변경 여부
- 임시 테이블 사용량
- 정렬 작업 발생 빈도