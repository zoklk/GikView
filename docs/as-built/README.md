# As-built 기록 (2026-12-27, 서비스 종료 시점)

> 이 디렉토리의 문서는 Claude(Anthropic)를 활용해 작성됨.

`docs/architecture/`는 설계 결정, 이 디렉토리는 **종료 직전 실제로 떠 있던 구현체**의 스냅샷이다.
센서를 GIST 하우스로 인계하면서 온프레 클러스터와 클라우드 자원을 정리했고, 삭제 전에 아래를 남겼다.

| 경로 | 내용 |
|---|---|
| `grafana/*.jpg` | Grafana 대시보드 4종 스크린샷 |
| Release [`as-built-2026-12-27`](https://github.com/zoklk/GikView/releases/tag/as-built-2026-12-27) | `aws` CLI describe/list 원본 JSON 105개 (정제본)와 수집 스크립트 `dump.sh` |
| Release [`data-2026-12-27`](https://github.com/zoklk/GikView/releases/tag/data-2026-12-27) | InfluxDB `occupancy` 테이블 일별 parquet export |

정제 기준: IAM 사용자/그룹, 결제·예산 정보, SNS 구독 이메일, S3 소유자 ID, 빈 결과 파일은 제외했다. gitleaks 8.30.1 스캔 결과는 CloudFront OAC ID 4건(오탐)뿐이다. 계정 ID와 ARN은 기존 레포에 이미 있는 값이라 그대로 뒀다.

## AWS (계정 `585192672325`, `ap-northeast-2`. ACM·CloudFront만 글로벌/`us-east-1`)

### DynamoDB (전부 on-demand)

| 테이블 | PK | Streams | TTL | 항목 수 |
|---|---|---|---|---|
| `gikview-rooms-{prod,dev}` | `room_id` | `NEW_IMAGE` | 없음 | 각 8 |
| `gikview-connections-{prod,dev}` | `connection_id` | 없음 | `expires_at` | 0 |
| `gikview-metrics-{prod,dev}` | `metric` | 없음 | 없음 | prod 1 |

### Lambda (python3.14, arm64, timeout 3s, 레이어 없음)

| 함수 | 핸들러 | 메모리 | 환경변수 |
|---|---|---|---|
| `gikview-ws-handler-{stage}` | `handler.lambda_handler` | 512MB | `CONNECTIONS_TABLE`, `ROOMS_TABLE`, `METRICS_TABLE`, `WS_ENDPOINT` |
| `gikview-ws-broadcast-{stage}` | `broadcast.lambda_handler` | 128MB | `CONNECTIONS_TABLE`, `ROOMS_TABLE`, `WS_ENDPOINT` |
| `gikview-ws-authorizer-{stage}` | `authorizer.lambda_handler` | 128MB | 없음 |

- 6개 함수 모두 같은 zip(`s3://gikview-backend-{stage}/lambda.zip`, 4.4KB)을 쓰고 핸들러만 다르다. 마지막 배포 2026-06-16.
- Event source mapping 2개(`rooms` Streams → `broadcast`, batch 10).

### API Gateway

- WebSocket API `gikview-ws` (`7t5yk4e8vf`), stage `prod`/`dev`. stage variable `stage`로 Lambda를 분기한다 (`gikview-ws-handler-${stageVariables.stage}`).
- Route: `$connect`(CUSTOM authorizer), `$disconnect`, `ping`, `getState`. 전부 handler 통합.
- Authorizer `gikview-ws-authorizer`: REQUEST 타입, identity source `route.request.querystring.token`.
- access log 미설정, 실행 로그 OFF.

### S3 / CloudFront / ACM

| 자원 | 값 |
|---|---|
| `gikview-frontend-prod` | 객체 7개, 857KB. CloudFront OAC 전용 버킷 정책 |
| `gikview-frontend-dev` | 객체 7개, 857KB |
| `gikview-backend-{prod,dev}` | `lambda.zip` 1개. 버킷 정책 없음 |
| CloudFront `ELY9DHUYAKNHJ` | `gikview.org`, `www.gikview.org` → `gikview-frontend-prod` (OAC `E2N1WFGKN2SOI7`) |
| CloudFront `E32CCSN6TOC198` | `dev.gikview.org` → `gikview-frontend-dev` (OAC `E3HZ64CKIR1IYY`) |
| ACM (`us-east-1`) | `gikview.org`, `*.gikview.org`. Amazon 발급, DNS 검증, RSA-2048 |

CloudFront 공통: `redirect-to-https`, default root `index.html`, PriceClass_All, WAF·CloudFront Function 없음.

### IAM

| 구분 | 자원 |
|---|---|
| Roles Anywhere trust anchor | `gikview-step-ca-anchor` (step-ca Intermediate CA 번들) |
| Roles Anywhere profile | `gikview-edge-profile`(세션 8h) → `gikview-edgegw`, `gikview-web-visibility-profile`(1h) → `gikview-web-visibility` |
| edge role | `gikview-edgegw`: CN=`edge-gateway`만 assume, `gikview-rooms-*` PutItem/UpdateItem |
| edge role | `gikview-web-visibility`: CN=`web-visibility`만 assume, `gikview-metrics-*` GetItem |
| Lambda 실행 role | `gikview-ws-{authorizer,handler,broadcast}-{prod,dev}-role-*` 6개 |
| CI role | `gikview-{frontend,backend}-ci-{prod,dev}` 4개. GitHub OIDC, `repo:zoklk/GikView:*` 한정 |
| OIDC provider | `token.actions.githubusercontent.com` |
| 관리형 정책 | 콘솔이 자동 생성한 `AWSLambdaBasicExecutionRole-*` 9개 (3개는 미연결) |

### 관측

- CloudWatch 알람 3개 → SNS `gikview-ops-alarms` → 이메일. 전부 prod 대상, 5분 1회 평가.
  - `lambda-authorizer-errors` (Errors ≥ 3), `lambda-broadcast-errors` (Errors ≥ 3), `lambda-handler-throttles` (Throttles ≥ 1)
- 로그 그룹 5개 (`/aws/lambda/gikview-ws-*`, 보존기간 무제한). 가장 큰 것은 `broadcast-prod` 32MB.
- 그 외 Secrets Manager, SSM, EventBridge, WAF, KMS, EC2, Route 53에는 자원 없음.

## 설계 문서와 달랐던 점

덤프에서 확인된 사실만 적는다. 원인은 조사하지 않았다.

1. **Streams → broadcast 매핑이 prod·dev 모두 `Disabled` 상태였다.** 상태 사유 `Unrecoverable error`, 마지막 변경 2026-07-23 02:11 KST. 이 시점 이후 DynamoDB 변경이 broadcast Lambda를 트리거하지 않았다는 뜻이다. 클라이언트는 `getState` 응답으로만 상태를 받았을 것이다. `lambda-broadcast-errors` 알람은 호출 자체가 없어 `OK`로 남아 있었다.
2. **Authorizer가 API 단위 1개이고 `gikview-ws-authorizer-dev`를 가리킨다.** prod stage의 `$connect`도 dev authorizer 함수로 검증됐다. `gikview-ws-authorizer-prod`는 배포만 되고 호출 경로가 없었다. `lambda-authorizer-errors` 알람은 prod 함수를 보고 있어 실제 호출을 감시하지 못했다.
3. `gikview-edgegw` 정책의 리소스는 `gikview-rooms-*`로 dev 테이블도 쓸 수 있었다 (문서는 `gikview-rooms-prod` 한정).
4. `gikview-ws-authorizer-dev` 로그 그룹만 있고 `authorizer-prod` 로그 그룹은 없다 (2번과 일치).
5. API Gateway access log는 설정돼 있지 않았다 (문서는 query string 필드 제거를 전제).
6. 사용되지 않는 통합 `zappv8h`(handler-prod 직접 지정)가 남아 있었다.

## 온프레 (K3s, RPi4 × 3)

- K3s `v1.34.6+k3s1`, `e-s1`(control-plane, etcd) + `e-s2`, `e-s3`. 종료 시점 3노드 Ready, 가동 203일.
- InfluxDB 3 Core 3.9.2. `gikview.occupancy` 26,738,349행 (2026-06-02 ~ 2026-12-27). 데이터 디렉토리 411MB, parquet 파일 약 29,000개.
- Core는 쿼리당 parquet 432개 제한이 있어 하루(약 144개) 단위로 export했다.
- Grafana 대시보드 4종: data pipeline, cluster resources, network (hubble), web demand. 정의는 `edge/helm/grafana/templates/configmap-dashboards.yaml`.

## Cloudflare

대시보드 수동 관리라 코드가 없다. 종료 시점 구성:

- Zero Trust team domain `broad-salad-4d81.cloudflareaccess.com`
- Tunnel(원격 관리형) → public hostname `grafana.gikview.org` → `http://grafana.gikview.svc.cluster.local:3000`
- Access application `gikview-grafana` (self-hosted), GitHub IdP 로그인 정책
- DNS: `gikview.org`, `www`, `dev`(CloudFront), `grafana`(터널), ACM 검증 CNAME

## 누적 트래픽 (CloudWatch, 2026-06 ~ 2026-12-27, 30일 구간 합계)

| 지표 | prod 합계 | 비고 |
|---|---|---|
| WebSocket 연결 (`ConnectCount`) | 2,391 | 첫 30일 1,017, 이후 월 130~340 |
| WebSocket 메시지 (`MessageCount`) | 23,688 | 8월 이후 월 500~1,400 (push 중단 영향) |
| handler 호출 | 7,956 | |
| broadcast 호출 | 72,533 | 7월 23일 이후 0 |
| authorizer 호출 | 3,090 | 전부 `authorizer-dev` 함수 (prod 함수 0) |
| CloudFront 요청 (`gikview.org`) | 159,890 | 전송량 243MB |
| DynamoDB `rooms-prod` 쓰기 | 452,031 WCU | `rooms-dev`도 동일 수치 |
| 센서 메시지 (InfluxDB 행) | 26,738,349 | 일 평균 약 13만 |

dev stage는 첫 30일에만 연결 638회, 메시지 7,899건. `gikview-metrics-prod`의 `connect` 카운터는 1,023 (계측 추가 이후 누적).
