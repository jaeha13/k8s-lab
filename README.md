# 파드는 Running인데 서비스는 죽어 있다면?

kind로 OOMKilled와 livenessProbe를 직접 재현한 실습 기록입니다. (2026.12.31)

## 요약

| 실험 | 결과 |
| --- | --- |
| 메인 프로세스가 메모리 limit 초과 | OOMKilled(137), 반복 재시작, CrashLoopBackOff |
| 내부 웹 서버만 종료, probe 없음 | 파드는 Running, 재시작 0, 접속 거부 |
| 같은 상황, livenessProbe 추가 | 컨테이너 재시작(RESTARTS 1), 웹 서버 복구 |

## 환경

Windows, Docker Desktop 4.103.0, kind v0.33.0, kubectl v1.36.1, Kubernetes v1.37.0

```bash
kind create cluster --name lab
kubectl get nodes
```

![노드 Ready](images/01-nodes.png)

## 1. OOMKilled 재현

[oom.yaml](oom.yaml): limit은 128Mi인데 20초 뒤 200MB를 사용합니다.

```bash
kubectl apply -f oom.yaml
kubectl get pod oom-test -w
```

![OOMKilled 반복](images/02-oomkilled.png)

- **OOMKilled**: 메모리 limit을 넘어 강제 종료
- **Running**: kubelet이 컨테이너를 자동 재시작
- **CrashLoopBackOff**: 원인이 아니라 재시작을 잠시 기다리는 상태

### 원인 확인

```bash
kubectl describe pod oom-test
```

![describe 결과](images/03-describe.png)

`Reason: OOMKilled`, `Exit Code: 137`(128 + SIGKILL 9), `Restart Count: 5`

## 2. Running인데 서비스는 안 되는 상황

컨테이너의 1번 프로세스는 `sleep`, 웹 서버는 백그라운드 프로세스로 띄웠습니다.
처음에는 [probe.yaml](probe.yaml)에서 `livenessProbe` 부분을 뺀 상태로 실행했습니다.
OOM이 아니라 `kill -9`로 **웹 서버만 직접 종료**해 상황을 만들었습니다.

![probe 없음](images/04-running-no-probe.png)

파드는 `Running`이지만 컨테이너 안에서 접속하면 `ConnectionRefusedError`가 발생했습니다.

## 3. livenessProbe 추가

5초마다 8000 포트를 확인하고, 3번 연속 실패하면 컨테이너를 재시작하도록 설정했습니다.

![probe 추가 후 재시작](images/05-probe-restart.png)

웹 서버를 다시 종료하자 `RESTARTS`가 1이 되었고, 프로세스가 다시 올라왔습니다.

## 막혔던 것과 해결

| 문제 | 원인과 해결 |
| --- | --- |
| `kubectl version`에서 서버 연결 실패 | 클러스터 생성 전이었음 |
| `cat` 명령이 안 됨 | cmd에서는 `type` 사용 |
| `kill` 명령 syntax error | cmd에서는 작은따옴표 대신 큰따옴표 사용 |
| 파드 설정 변경이 거부됨 | 실행 중인 파드는 probe를 바꿀 수 없어 삭제 후 재생성 |
| `ps: command not found` | slim 이미지라 `/proc`로 확인 |

```bash
for p in /proc/[0-9]*; do echo "${p#/proc/} $(tr '\0' ' ' < $p/cmdline)"; done
```

## 배운 점

- `Running`은 서비스가 정상이라는 보장이 아닙니다.
- livenessProbe는 재시작을 해 줄 뿐, 원인을 해결하지는 않습니다.
- OOM 때 어떤 프로세스가 종료되는지는 cgroup 버전과 kubelet 설정에 따라 다를 수 있습니다.

## 다음에 해 볼 것

- [ ] readinessProbe를 추가해 트래픽 제외 확인
- [ ] Probe 실패 이벤트 확인
- [ ] Deployment로 바꿔 replica 운영
