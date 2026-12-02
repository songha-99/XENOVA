# XENOVA

Raspberry Pi 4와 Xen 하이퍼바이저 위의 여러 VM을 관측·제어하고, 자율주행 차량의 상태와 장애 대응 과정을 시각화한 멀티 OS 관리 플랫폼입니다.

2026.10–2026.11 · 6인 팀 · SSAFY 기업연계 자율 프로젝트

![XENOVA 운전자 화면](docs/images/driver-display.png)

## 프로젝트 개요

차량의 여러 제어 기능을 하나의 중앙 컴퓨터에 통합하면, 한 기능의 장애가 다른 기능으로 번지지 않도록 격리하고 상태를 정확히 관측해야 합니다. XENOVA는 Raspberry Pi 4에 Xen을 올리고 Zephyr A/B와 Debian VM을 실행해 이러한 구조를 소형 자율주행 차량으로 검증한 프로젝트입니다.

```text
Web Admin Console ── Spring Boot / MySQL / Redis
        │ REST · WebSocket · MQTT
Raspberry Pi 4 + Xen
        ├─ dom0: VM 관리, 복구, Gateway, Display
        ├─ Zephyr A/B: 주행 Active / Standby
        └─ Debian VM: 인터랙션 서비스
        │
Jetson Nano ── ESP32 ── Motor / Steering / ToF
```

## 관리 콘솔

관리 콘솔에서는 VM의 현재 상태와 자원 사용량을 확인하고, 생성·정지·삭제·자원 조정 같은 작업을 실행할 수 있습니다.

<p align="center">
  <img src="docs/images/vm-overview.png" width="48%" alt="XENOVA VM Overview">
  <img src="docs/images/cpu-monitoring.png" width="48%" alt="XENOVA CPU 모니터링">
</p>

<p align="center">
  <img src="docs/images/network-monitoring.png" width="48%" alt="XENOVA 네트워크 모니터링">
  <img src="docs/images/vm-management.png" width="48%" alt="XENOVA VM 관리">
</p>

VM 생성은 템플릿 선택, 자원 설정, 최종 확인 단계로 나눴습니다. 생성처럼 오래 걸리는 작업은 화면을 이동하거나 다른 탭을 열어도 진행 맥락을 유지하도록 구성했습니다.

![XENOVA VM 생성](docs/images/vm-create.png)

## 차량 화면과 장애 상태

차량 화면은 속도, 조향, 배터리, 주행 모드와 연결 상태를 한 화면에 표시합니다. 단일 통신 실패를 바로 연결 단절로 처리하지 않고, 연결 중·갱신 지연·연결 끊김·범위 밖 상태를 구분했습니다.

![XENOVA 안전 정지 화면](docs/images/safe-stop.png)

## 담당 영역

관리 콘솔과 차량 화면의 프론트엔드 주 담당으로 참여했습니다.

- VM Overview·CPU·Memory·Network 관측 화면 구현
- VM 생성·정지·삭제, 메모리·vCPU 조정과 vCPU 핀닝 UI 구현
- 운전자용 속도·조향·배터리·주행 모드 계기판 구현
- 비동기 명령의 접수와 최종 완료·실패·거절 상태 분리
- 다중 탭 세션 복구, 요청 타임아웃과 자동 재연결 처리
- 런타임 입력 검증과 사용자용 오류 문구 정리
- Vitest, Testing Library, MSW 기반 회귀 테스트 작성
- 차량 상태의 freshness를 제공하기 위한 Spring 백엔드 일부 기여

### 일시 오류와 실제 연결 끊김 구분

1초 주기의 상태 조회가 한 번 실패할 때마다 전체 화면이 연결 끊김으로 바뀌는 문제가 있었습니다. 연속 실패 기준을 두고, 마지막 정상 상태와 데이터 신선도를 분리했습니다. 잘못된 WebSocket 프레임은 경계에서 버리고 마지막 정상 값을 유지했으며, 실패 종류에 따라 재연결 또는 중단 정책을 다르게 적용했습니다.

### 오래 걸리는 VM 작업의 상태 유지

VM 생성은 수 분 이상 걸릴 수 있습니다. 생성 시작 시각과 대상을 브라우저 저장소에 기록하고 `useSyncExternalStore`로 구독해, 화면 이동·새로고침·다른 탭에서도 같은 진행 상태를 보여 줬습니다. 실제 VM이 실행 상태가 되면 추적을 종료하고, 완료 전에는 잘못된 제어 명령을 보내지 못하도록 막았습니다.

### 운영 화면과 개발 도구 분리

mock 시나리오와 컴포넌트 견본 화면이 운영 번들에 포함되지 않도록 빌드 상수로 진입점을 분리했습니다. Vite의 dead code elimination을 이용해 개발용 import를 제거하고, 일반 빌드에서는 MSW worker 파일도 결과물에서 제외했습니다.

## 기술 구성

| 구분 | 기술 |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query |
| Test | Vitest, Testing Library, MSW |
| Backend | Java 21, Spring Boot, MySQL, Redis, MQTT |
| Platform | Xen, Yocto, Zephyr RTOS, FastAPI, Mosquitto |
| Vehicle | Jetson Nano, OpenCV, OAK-D Lite, ESP32 |
| Delivery | Docker Compose, Jenkins, Nginx |

## 구현 결과

| 항목 | 결과 |
|---|---|
| Raspberry Pi 4에서 Xen과 게스트 VM 구동 | 완료 |
| 웹에서 VM 상태 관측 및 생성·정지·삭제 | 완료 |
| 자율주행 차량 단독 주행 | 완료 |
| VM을 경유한 실차 주행 및 장애 시 VM 전환 | 미완성 |

플랫폼의 VM 관리와 차량의 단독 자율주행은 각각 동작했지만, VM이 실제 차량을 제어하고 장애 시 대기 VM으로 넘기는 종단 통합은 일정 안에 마무리하지 못했습니다. 관리 콘솔에서는 mock 시나리오로 장애·인계·복구 흐름을 검증했습니다. 설계 목표와 실제 검증 결과를 구분해 기록했습니다.

전체 시스템 아키텍처, 장애 시나리오와 실행 방법은 기존 팀 문서인 [PROJECT_README.md](docs/PROJECT_README.md)에 보존했습니다.
