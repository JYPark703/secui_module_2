# 서버 리소스 모니터링 시스템 PRD

## 1. 개요

### 1.1 목적
실시간 서버 리소스 사용률을 모니터링하여 시스템 성능 문제를 사전에 감지하고 대응할 수 있는 모니터링 시스템을 구축합니다.

### 1.2 범위
- CPU 사용률 모니터링 (전체/코어별)
- 메모리 사용량 모니터링
- 디스크 I/O 모니터링
- 네트워크 대역폭 모니터링

## 2. 기능 요구사항

### 2.1 CPU 모니터링
**설명**: 서버의 CPU 사용률을 실시간으로 수집하고 분석

**기능**:
- 전체 CPU 사용률 측정 (%)
- 코어별 CPU 사용률 측정
- 프로세스별 CPU 사용률 Top N 조회
- CPU 사용률 임계값 초과 시 알림

**메트릭**:
- `cpu.usage.total` - 전체 CPU 사용률 (0-100%)
- `cpu.usage.per_core` - 코어별 사용률 배열
- `cpu.load_average` - 1분, 5분, 15분 평균 부하

### 2.2 메모리 모니터링
**설명**: 시스템 메모리 사용 현황을 추적

**기능**:
- 전체 메모리 용량 및 사용량 측정
- 사용 가능한 메모리 용량 계산
- 메모리 사용률 (%) 계산
- 스왑 메모리 사용량 추적

**메트릭**:
- `memory.total` - 전체 메모리 (bytes)
- `memory.used` - 사용 중인 메모리 (bytes)
- `memory.available` - 사용 가능한 메모리 (bytes)
- `memory.usage_percent` - 메모리 사용률 (%)
- `memory.swap.total` - 전체 스왑 메모리
- `memory.swap.used` - 사용 중인 스왑 메모리

### 2.3 디스크 I/O 모니터링
**설명**: 디스크 읽기/쓰기 성능 측정

**기능**:
- 디스크별 읽기/쓰기 속도 측정
- 디스크 사용률 (%) 측정
- IOPS (Input/Output Operations Per Second) 측정
- 디스크 대기 시간 측정

**메트릭**:
- `disk.read_bytes_per_sec` - 초당 읽기 바이트
- `disk.write_bytes_per_sec` - 초당 쓰기 바이트
- `disk.read_count` - 읽기 작업 횟수
- `disk.write_count` - 쓰기 작업 횟수
- `disk.usage_percent` - 디스크 사용률 (%)
- `disk.free_space` - 여유 공간 (bytes)

### 2.4 네트워크 모니터링
**설명**: 네트워크 트래픽 및 대역폭 사용량 측정

**기능**:
- 네트워크 인터페이스별 트래픽 측정
- 인바운드/아웃바운드 대역폭 측정
- 패킷 손실률 측정
- 네트워크 에러 카운트

**메트릭**:
- `network.bytes_sent` - 송신 바이트 수
- `network.bytes_recv` - 수신 바이트 수
- `network.packets_sent` - 송신 패킷 수
- `network.packets_recv` - 수신 패킷 수
- `network.errors_in` - 수신 에러 수
- `network.errors_out` - 송신 에러 수
- `network.bandwidth.inbound` - 인바운드 대역폭 (Mbps)
- `network.bandwidth.outbound` - 아웃바운드 대역폭 (Mbps)

## 3. 비기능 요구사항

### 3.1 성능
- 메트릭 수집 주기: 5초 (설정 가능)
- 메트릭 수집 시 시스템 오버헤드: CPU 사용률 1% 미만
- 데이터 저장 지연시간: 100ms 이내

### 3.2 확장성
- 최소 100대 서버 동시 모니터링 지원
- 시계열 데이터 최소 30일 보관
- 메트릭 추가/삭제 시 시스템 재시작 불필요

### 3.3 안정성
- 모니터링 에이전트 가용성: 99.9%
- 메트릭 수집 실패 시 재시도 메커니즘
- 네트워크 단절 시 로컬 버퍼링 기능

### 3.4 보안
- 메트릭 데이터 전송 시 TLS 암호화
- 인증된 서버만 메트릭 전송 허용
- 민감한 정보(프로세스 명령어 인자 등) 마스킹

## 4. 기술 스택

### 4.1 메트릭 수집
- **Python 3.8+** - 메인 개발 언어
- **psutil** - 시스템 메트릭 수집 라이브러리
- **py-cpuinfo** - 상세한 CPU 정보 수집

### 4.2 데이터 저장
- **Prometheus** - 시계열 데이터베이스
- 또는 **InfluxDB** - 대안 시계열 DB
- **Redis** - 실시간 메트릭 캐싱

### 4.3 시각화
- **Grafana** - 대시보드 구축
- 또는 **커스텀 웹 대시보드** (FastAPI + React)

### 4.4 알림
- **Alertmanager** (Prometheus 연동)
- **Webhook** 지원 (Slack, Discord 등)

## 5. 시스템 아키텍처

```
┌─────────────────┐
│  Target Server  │
│                 │
│  ┌───────────┐  │
│  │  Agent    │  │ ← psutil로 메트릭 수집
│  │  (Python) │  │
│  └─────┬─────┘  │
└────────┼────────┘
         │ HTTP/gRPC
         │ (5초마다)
         ▼
┌─────────────────┐
│  Collector      │
│  (API Server)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Time Series DB │
│  (Prometheus/   │
│   InfluxDB)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Visualization  │
│  (Grafana)      │
└─────────────────┘
```

## 6. 구현 단계

### Phase 1: 기본 메트릭 수집 (Week 1-2)
- [ ] psutil 기반 메트릭 수집 모듈 개발
- [ ] CPU, 메모리 메트릭 수집 구현
- [ ] 로컬 파일 시스템에 메트릭 저장
- [ ] 단위 테스트 작성

### Phase 2: 디스크/네트워크 메트릭 (Week 3)
- [ ] 디스크 I/O 메트릭 수집 구현
- [ ] 네트워크 메트릭 수집 구현
- [ ] 메트릭 포맷 표준화 (JSON/Prometheus format)

### Phase 3: 데이터 전송 및 저장 (Week 4)
- [ ] HTTP API 서버 개발 (FastAPI)
- [ ] Prometheus 연동
- [ ] 메트릭 익스포터 구현

### Phase 4: 시각화 및 알림 (Week 5-6)
- [ ] Grafana 대시보드 구성
- [ ] 임계값 기반 알림 규칙 설정
- [ ] Webhook 알림 구현

### Phase 5: 프로덕션 준비 (Week 7-8)
- [ ] 성능 최적화
- [ ] 문서화 (API 문서, 운영 가이드)
- [ ] 배포 자동화 (Docker, Kubernetes)
- [ ] 모니터링 에이전트 설치 스크립트

## 7. 데이터 모델

### 7.1 메트릭 데이터 구조
```json
{
  "timestamp": "2024-02-02T14:30:00Z",
  "hostname": "server-01",
  "metrics": {
    "cpu": {
      "usage_total": 45.2,
      "usage_per_core": [40.1, 50.3, 42.5, 48.0],
      "load_average": [1.5, 1.8, 2.1]
    },
    "memory": {
      "total": 16000000000,
      "used": 8000000000,
      "available": 8000000000,
      "usage_percent": 50.0
    },
    "disk": {
      "/": {
        "read_bytes_per_sec": 1048576,
        "write_bytes_per_sec": 524288,
        "usage_percent": 65.5
      }
    },
    "network": {
      "eth0": {
        "bytes_sent": 1024000,
        "bytes_recv": 2048000,
        "bandwidth_inbound_mbps": 16.4,
        "bandwidth_outbound_mbps": 8.2
      }
    }
  }
}
```

## 8. 알림 규칙 예시

| 메트릭 | 임계값 | 심각도 | 알림 채널 |
|--------|--------|--------|-----------|
| CPU 사용률 | > 80% (5분 지속) | Warning | Slack |
| CPU 사용률 | > 95% (1분 지속) | Critical | Slack + PagerDuty |
| 메모리 사용률 | > 90% | Warning | Slack |
| 디스크 사용률 | > 85% | Warning | Slack |
| 디스크 사용률 | > 95% | Critical | Slack + Email |
| 네트워크 에러율 | > 1% | Warning | Slack |

## 9. API 명세

### 9.1 메트릭 수집 API
```
POST /api/v1/metrics
Content-Type: application/json
Authorization: Bearer <token>

Body: 메트릭 데이터 JSON
Response: 200 OK
```

### 9.2 메트릭 조회 API
```
GET /api/v1/metrics?hostname=server-01&start=<timestamp>&end=<timestamp>
Response: 메트릭 데이터 배열
```

### 9.3 헬스체크 API
```
GET /health
Response: {"status": "ok", "version": "1.0.0"}
```

## 10. 운영 고려사항

### 10.1 모니터링 대상
- 프로덕션 서버
- 스테이징 서버
- 데이터베이스 서버
- 로드 밸런서

### 10.2 백업 및 복구
- 메트릭 데이터 일일 백업
- 최소 30일 데이터 보관
- 장애 발생 시 1시간 이내 복구 목표

### 10.3 비용 최적화
- 오래된 메트릭 데이터 다운샘플링
- 중요도 낮은 메트릭 수집 주기 확대
- 압축 저장 활용

## 11. 성공 지표

- 메트릭 수집 성공률 > 99.5%
- 알림 정확도 (False Positive < 5%)
- 평균 문제 감지 시간 < 1분
- 대시보드 로딩 시간 < 2초
- 사용자 만족도 > 4.0/5.0

## 12. 참고 문서

- [psutil Documentation](https://psutil.readthedocs.io/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Grafana Dashboard Guidelines](https://grafana.com/docs/grafana/latest/dashboards/)
