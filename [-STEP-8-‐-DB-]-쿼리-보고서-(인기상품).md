# 주문 테이블 인덱스 최적화 분석 보고서

## 서론
- 경로 표기법(DatePathProvider)을 활용한 주문 테이블 인덱스 최적화에 대한 분석입니다. 
- 최근 3일간 많이 팔린 상품 조회 시 발생하는 병목 현상을 해결하기 위한 접근 방식과 적용된 최적화 기법을 정리했습니다.

## 본론

### 1. DB 병목지점 (인기상품)

#### 1.1 요구사항
- 최근 3일간 00:00 - 23:59까지 최신 주문에서 많이 팔린 상품 5개를 조회

#### 1.2 접근방식
- 일자별 조회 시 `Date_Format(create_date, '%y-%m-%d')` 사용은 인덱스를 활용할 수 없음
- 범위 조회를 위해 경로 표기법 방식 사용 (`DatePathProvider`)
- 25년 1월 1일부터 '00000'을 시작으로 하루가 지나면 '00001'로 증가하는 방식

### 2. Collation 분석

#### 2.1 Collation 설정
```sql
ALTER TABLE orders
    MODIFY COLUMN date_path varchar(5)
        CHARACTER SET utf8mb4
        COLLATE utf8mb4_0900_ai_ci
        NOT NULL;
```

#### 2.2 설정 상세
- `utf8mb4`: 4바이트 UTF-8 인코딩 (이모지, 한글, 특수문자 지원)
- `0900`: MySQL 8.0 버전의 최신 규칙셋
- `ai`: accent-insensitive (악센트 무시)
- `ci`: case-insensitive (대소문자 무시)

### 3. 쿼리 성능 분석

#### 3.1 분석 대상 쿼리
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

#### 3.2 인덱스 개선 전/후 비교

##### 개선 전 실행 계획
| 항목 | 내용 |
|------|------|
| 테이블 스캔 | ALL (전체 테이블 스캔) |
| 스캔 행수 | 99,238 |
| 필터링 | 11.11% |
| 특이사항 | Using temporary; Using filesort |

##### 개선 후 실행 계획
| 항목 | 내용 |
|------|------|
| 테이블 스캔 | range (인덱스 범위 스캔) |
| 스캔 행수 | 25,420 (74.4% 감소) |
| 필터링 | 100% |
| 특이사항 | Using index; Using temporary; Using filesort |

#### 3.3 적용된 인덱스
```sql
CREATE INDEX idx_date_path_order_id ON orders (date_path, order_id);
CREATE INDEX idx_order_items_order_id ON order_items (order_id);
CREATE INDEX idx_sku_ea ON order_items (sku_id, ea);
```

### 4. 성능 개선 결과

#### 4.1 주요 개선사항
1. 테이블 스캔 방식 개선
   - 전체 테이블 스캔 → 인덱스 범위 스캔
   - 데이터 접근량 74.4% 감소

2. 인덱스 최적화
   - 복합 인덱스 활용
   - 커버링 인덱스 적용

#### 4.2 추가 개선 필요사항
1. 임시 테이블 생성 및 정렬 작업 최적화
2. GROUP BY, ORDER BY 연산 최적화

## 결론
- 경로 표기법과 인덱스 최적화를 통해 데이터 접근량을 74.4% 감소시켰습니다.
- 추가적인 정렬 작업과 임시 테이블 생성에 대한 최적화가 필요합니다.
- 지속적인 모니터링을 통해 성능 개선 효과를 검증할 예정입니다.