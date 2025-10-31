# HypeLink CI/CD 파이프라인 문서

## 1. 개요

HypeLink 프로젝트는 Spring Boot 백엔드와 Vue.js 프론트엔드로 구성된 웹 애플리케이션입니다. 본 문서는 GitHub Webhook을 통해 트리거되는 Jenkins 기반 CI/CD 파이프라인과 Kubernetes Blue-Green 배포 전략을 설명합니다.

### 주요 기술 스택
- **Backend**: Spring Boot, Gradle 8.9, JDK 17
- **Frontend**: Vue.js, Node.js 22.17.1
- **CI/CD**: Jenkins (Kubernetes 내 실행), Kaniko
- **Container Registry**: Docker Hub
- **Orchestration**: Kubernetes (온프레미스)
- **Deployment Strategy**: Blue-Green Deployment
- **Notification**: Discord Webhook

---

## 2. 인프라 구성

### 2.1 온프레미스 Kubernetes 클러스터
HypeLink 프로젝트는 자체 서버를 활용한 온프레미스 Kubernetes 클러스터 환경에서 운영됩니다. 여러 대의 물리 서버를 클러스터로 구성하여 고가용성과 확장성을 확보했습니다.

### 2.2 Ansible 기반 자동 구성
Kubernetes 클러스터 구축 및 설정은 Ansible을 활용하여 자동화되었습니다. 이를 통해 일관된 환경 구성과 빠른 인프라 프로비저닝이 가능합니다.

**관련 파일 위치**: `cicd/` 폴더
- Ansible 플레이북 및 설정 파일
- Dockerfile (백엔드/프론트엔드)
- Kubernetes 매니페스트 파일

> 상세한 Ansible 구성 파일은 GitHub 레포지토리의 `cicd/` 디렉토리를 참고하세요.

---

## 3. CI/CD 파이프라인 아키텍처

### 3.1 전체 플로우 다이어그램

GitHub (Push) → Webhook → Jenkins → Build → Kaniko → Docker Hub → K8S Blue-Green → Discord


### 3.2 파이프라인 개요

1. **트리거**: 개발자가 GitHub main 브랜치로 코드를 Push 또는 Merge
2. **Webhook**: GitHub Webhook이 Jenkins로 이벤트 전달
3. **빌드**: Jenkins가 백엔드(Gradle) 또는 프론트엔드(npm) 빌드 수행
4. **컨테이너화**: Kaniko를 사용하여 Docker 이미지 빌드
5. **푸시**: Docker Hub로 이미지 업로드
6. **배포**: Kubernetes에 Blue-Green 방식으로 배포
7. **알림**: Discord로 배포 결과 전송

---

## 4. 상세 플로우

### 4.1 GitHub Webhook 설정

GitHub 레포지토리에 Webhook이 설정되어 있으며, main 브랜치로의 Push 이벤트 발생 시 Jenkins로 POST 요청을 전송합니다.

**이벤트**: Push (main 브랜치)  
**상태**: ✅ Active

### 4.2 Jenkins 파이프라인 실행

Jenkins는 Kubernetes 클러스터 내에서 Pod 형태로 실행되며, Webhook 이벤트를 수신하면 해당 프로젝트의 Jenkinsfile을 기반으로 파이프라인을 실행합니다.

#### Jenkins Pod 구성
- **빌드 컨테이너**: Gradle (백엔드) 또는 Node.js (프론트엔드)
- **Kaniko 컨테이너**: 이미지 빌드 전용 컨테이너

### 4.3 Kaniko를 통한 Docker 이미지 빌드

#### Docker-in-Docker 문제와 Kaniko

전통적인 Docker 빌드는 Docker daemon이 필요하며, Kubernetes 환경에서는 Docker-in-Docker(DinD) 방식을 사용해야 합니다. 하지만 DinD는 다음과 같은 문제점이 있습니다:

- **보안 위험**: Privileged 모드 필요
- **성능 저하**: 중첩된 컨테이너 실행
- **복잡한 설정**: 추가 데몬 관리 필요

**Kaniko는 이러한 문제를 해결하는 대안입니다:**
- Docker daemon 없이 컨테이너 이미지 빌드 가능
- Kubernetes 환경에 최적화
- 보안 향상 (privileged 모드 불필요)
- Dockerfile을 직접 해석하여 이미지 레이어 생성

#### Docker Hub 인증

Jenkins에 저장된 Docker Hub 인증 정보를 통해 Kaniko가 빌드된 이미지를 Docker Hub로 푸시합니다.

#### Kaniko 빌드 과정

1. **Context 지정**: 빌드에 필요한 소스코드 경로
2. **Dockerfile 지정**: Dockerfile 위치
3. **Destination 지정**: 이미지 태그 (빌드 번호 + latest)
4. **최적화**: 캐싱과 스냅샷 기능을 활용하여 빌드 속도를 향상시키고 이미지 레이어를 최적화합니다.

#### 이미지 저장소

빌드된 이미지는 Docker Hub에 저장됩니다:
- **백엔드**: `hypelink-back:{BUILD_NUMBER}`, `hypelink-back:latest`
- **프론트엔드**: `hypelink-front:{BUILD_NUMBER}`, `hypelink-front:latest`

### 4.4 Blue-Green 배포 전략

#### Blue-Green 배포란?

Blue-Green 배포는 무중단 배포를 위한 전략으로, 두 개의 동일한 프로덕션 환경(Blue/Green)을 유지하며 교대로 배포하는 방식입니다.

**장점**:
- 무중단 배포 (Zero Downtime)
- 즉각적인 롤백 가능
- 새 버전 검증 후 트래픽 전환

#### 배포 프로세스

1. **현재 버전 확인**: Kubernetes Service의 selector를 확인하여 현재 활성 버전(Blue/Green) 판별
2. **새 버전 배포**: 비활성 버전의 Deployment에 새 이미지로 배포
3. **Health Check**: Kubernetes의 Startup, Liveness, Readiness Probe로 새 버전 상태 확인
4. **트래픽 전환**: Service의 selector를 새 버전으로 변경하여 트래픽 전환
5. **이전 버전 스케일 다운**: 이전 버전의 Replica를 0으로 축소

#### 백엔드 배포 상세

- **Deployment 이름**: `spring-deployment-blue` / `spring-deployment-green`
- **Service 이름**: `hypelink-svc`
- **Replicas**: 2
- **Container Port**: 8080
- **Strategy**: RollingUpdate

**Health Check**:
- **Startup Probe**: 애플리케이션 초기 시작 확인 (`/api/health/health`)
- **Liveness Probe**: 애플리케이션 정상 동작 여부 확인 (`/api/health/health`)
- **Readiness Probe**: 트래픽 수신 준비 상태 확인 (`/api/health/test`)

Kubernetes는 이러한 Health Check를 통해 Pod의 상태를 지속적으로 모니터링하며, 문제 발생 시 자동으로 Pod를 재시작하거나 트래픽을 차단합니다.

#### 프론트엔드 배포 상세

- **Deployment 이름**: `vue-deployment-blue` / `vue-deployment-green`
- **Service 이름**: `hypelink-front`
- **Replicas**: 1
- **Container Port**: 80
- **Strategy**: RollingUpdate

---

## 5. 백엔드 파이프라인 상세

### 5.1 Pipeline Stages

#### Stage 1: Checkout
- GitHub 레포지토리에서 main 브랜치 코드 체크아웃

#### Stage 2: Check File Structure
- 빌드 전 파일 구조 확인 (디버깅 목적)
- Workspace, build/libs, Dockerfile 등 주요 경로 확인

#### Stage 3: Gradle Build
- `./gradlew clean bootJar` 명령으로 Spring Boot JAR 파일 생성
- 빌드된 JAR 파일은 `build/libs/` 디렉토리에 저장

#### Stage 4: Kaniko Build & Push
- Kaniko를 사용하여 Docker 이미지 빌드
- Docker Hub에 이미지 푸시 (빌드 번호 태그 + latest 태그)

#### Stage 5: Deploy to Kubernetes
- SSH를 통해 K8S 마스터 노드 접속
- Blue-Green 배포 스크립트 실행
- 배포 완료 대기 (`kubectl rollout status`)
- 트래픽 전환 및 이전 버전 스케일 다운

#### Stage 6: Result
- 배포 완료 메시지 출력

### 5.2 Post Actions

#### Success
- Discord Webhook으로 성공 알림 전송
- 메시지 내용: 이미지 정보, 빌드 번호

#### Failure
- Discord Webhook으로 실패 알림 전송
- 디버깅을 위한 빌드 정보 포함

---

## 6. 프론트엔드 파이프라인 상세

### 6.1 Pipeline Stages

#### Stage 1: Checkout
- GitHub 레포지토리에서 main 브랜치 코드 체크아웃

#### Stage 2: Node.js Build
- `hperlinkMain` 디렉토리로 이동
- `npm ci`: package-lock.json 기반 의존성 설치 (CI 환경 최적화)
- `npm run build`: Vue.js 프로덕션 빌드 수행

#### Stage 3: Build & Push Docker Image with Kaniko
- Kaniko를 사용하여 Docker 이미지 빌드
- Context: `${WORKSPACE}/hperlinkMain`
- Docker Hub에 이미지 푸시

#### Stage 4: Deploy to Kubernetes
- SSH를 통해 K8S 마스터 노드 접속
- 현재 활성 버전(Blue/Green) 확인
- 새 버전 Deployment 생성 및 배포
- Health Check 완료 대기
- Service selector 업데이트로 트래픽 전환
- 이전 버전 스케일 다운

### 6.2 Post Actions

백엔드와 동일하게 Discord 알림 전송

---

## 7. 실패 시 대응 방안

### 7.1 빌드 실패 (Build Failure)

**발생 시점**: Gradle 빌드 또는 npm 빌드 단계에서 오류 발생

**자동 처리**:
- Jenkins 파이프라인이 즉시 중단됩니다
- 이미지 빌드 및 배포 단계가 실행되지 않습니다
- **이전 버전이 그대로 유지**되어 서비스에 영향이 없습니다
- Discord로 빌드 실패 알림이 전송됩니다

**원인 및 해결**:
- 컴파일 오류: 코드 수정 후 재배포
- 의존성 문제: package.json 또는 build.gradle 확인
- 테스트 실패: 실패한 테스트 케이스 수정

### 7.2 이미지 빌드 실패 (Kaniko Build Failure)

**발생 시점**: Kaniko로 Docker 이미지 빌드 중 오류 발생

**자동 처리**:
- `catchError` 블록으로 실패를 포착합니다
- 배포 단계가 실행되지 않습니다
- **이전 버전이 그대로 유지**되어 서비스에 영향이 없습니다
- Discord로 빌드 실패 알림이 전송됩니다

**원인 및 해결**:
- Dockerfile 오류: Dockerfile 문법 확인
- Docker Hub 인증 실패: Jenkins Secret 설정 확인
- 네트워크 문제: 일시적 문제일 수 있으므로 재시도

### 7.3 배포 실패 (Deployment Failure)

**발생 시점**: Kubernetes에 배포 중 오류 발생

**자동 처리**:
- `catchError` 블록으로 실패를 포착합니다
- Health Check를 통과하지 못한 경우 새 버전의 Pod가 Ready 상태가 되지 않습니다
- Service가 트래픽을 전환하지 않으므로 **이전 버전으로 계속 서비스됩니다**
- Blue-Green 배포 특성상 새 버전 배포가 완전히 성공하기 전까지 이전 버전이 유지됩니다
- Discord로 배포 실패 알림이 전송됩니다

**원인 및 해결**:
- Health Check 실패: 애플리케이션이 정상적으로 시작되지 않음 (`/api/health/health` 확인)
- 리소스 부족: Kubernetes 클러스터 리소스 확인
- ConfigMap/Secret 문제: 환경 변수 설정 확인

### 7.4 핵심 원칙

**무중단 서비스 보장**:
- 모든 단계에서 실패 시, 배포가 중단되고 이전 버전이 유지됩니다
- Blue-Green 배포 전략 덕분에 새 버전이 완전히 준비되기 전까지 트래픽이 전환되지 않습니다
- 사용자는 배포 실패를 인지할 수 없으며, 서비스 중단이 발생하지 않습니다

**알림 및 모니터링**:
- 모든 실패는 Discord Webhook을 통해 즉시 알림됩니다
- Jenkins 콘솔에서 상세한 오류 로그를 확인할 수 있습니다

---

## 8. 배포 흐름 요약

### 백엔드 배포 플로우
```
1. GitHub Push (main 브랜치)
2. Webhook 트리거 → Jenkins
3. Gradle로 Spring Boot 빌드 (bootJar)
4. Kaniko로 Docker 이미지 빌드
5. Docker Hub에 이미지 푸시
6. K8S에 Blue-Green 배포
   - 새 버전 Deployment 생성
   - Health Check 통과 확인
   - Service selector 업데이트
   - 이전 버전 스케일 다운
7. Discord 알림 전송
```

### 프론트엔드 배포 플로우
```
1. GitHub Push (main 브랜치)
2. Webhook 트리거 → Jenkins
3. npm으로 Vue.js 빌드
4. Kaniko로 Docker 이미지 빌드
5. Docker Hub에 이미지 푸시
6. K8S에 Blue-Green 배포
   - 새 버전 Deployment 생성
   - Health Check 통과 확인
   - Service selector 업데이트
   - 이전 버전 스케일 다운
7. Discord 알림 전송
```

---

## 9. 참고 자료

### GitHub 레포지토리
- **Backend**: https://github.com/beyond-sw-camp/be17-fin-MeshX-HypeLink-BE
- **Frontend**: https://github.com/beyond-sw-camp/be17-fin-MeshX-HypeLink-FE
- **CI/CD 설정 파일**: 각 레포지토리의 `cicd/` 디렉토리 참고

### 관련 문서
- [[Jenkins 공식 문서](https://www.jenkins.io/doc/)](https://www.jenkins.io/doc/)
- [[Kaniko 공식 문서](https://github.com/GoogleContainerTools/kaniko)](https://github.com/GoogleContainerTools/kaniko)
- [[Kubernetes Blue-Green 배포](https://kubernetes.io/blog/2018/04/30/zero-downtime-deployment-kubernetes-jenkins/)](https://kubernetes.io/blog/2018/04/30/zero-downtime-deployment-kubernetes-jenkins/)

---
