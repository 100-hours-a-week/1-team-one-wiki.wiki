### 개요
> **개발자 키우기**는 사용자가 설정한 주기에 맞춰 스트레칭 알림을 제공함으로써, 건강한 업무 습관 형성을 돕는 것을 목표로 합니다.<br/>사용자가 업무 중 할애하는 한정된 휴식 시간을 점유하는 서비스 특성상, 단 한 번의 접속 장애나 알림 누락도 사용자 경험(UX)과 신뢰도에 치명적인 영향을 미칠 수 있습니다. <br/> 이에 따라 본 프로젝트는 **무중단 안정성**과 **장애 격리**를 최우선 기술 가치로 생각하고, 이를 실현하기 위해 kubeadm을 활용하여 자체 관리형 쿠버네티스 클러스터를 직접 구축하려고 합니다.

### 목차

- [개요](#개요)

- [1. 도입 배경 및 필요성](#1-도입-배경-및-필요성)
  - [1.1 현재 시스템의 한계점 분석](#11-현재-시스템의-한계점-분석)
  - [1.2 오케스트레이션 도구 도입의 필요성](#12-오케스트레이션-도구-도입의-필요성)
  - [1.3 kubeadm 선택 이유](#13-구성형-쿠버네티스인-kubeadm을-선정한-이유)

- [2. 인프라 및 오케스트레이션 설계](#2-인프라-및-오케스트레이션-설계)
  - [2.1 서비스 배포 아키텍처](#21-서비스-아키텍처-다이어그램)
  - [2.2 데이터 흐름](#22-데이터-흐름)
  - [2.3 클러스터 토폴로지 및 노드 전략](#23-클러스터-토폴로지-및-노드-전략)
  - [2.4 네트워크 및 보안 전략](#24-네트워크-및-보안-전략)
  - [2.5 핵심 컴포넌트 선정](#25-핵심-컴포넌트-선정)

- [3. 운영 및 스케일링 전략](#3-운영-및-스케일링-전략)
  - [3.1 워크로드 관리 객체 정의](#31-워크로드-관리-객체-정의)
  - [3.2 오토스케일링 전략(HPA + CA)](#32-오토스케일링-전략hpa--ca)
  - [3.3 장애 대응 및 배포 전략](#33-장애-대응-및-배포-전략)

- [4. 상세 기술 명세](#4-상세-기술-명세)
  - [4.1 클러스터 프로비저닝 명세](#41-클러스터-프로비저닝-명세)
  - [4.2 주요 오브젝트 매니페스트](#42-주요-오브젝트-매니페스트)
<br/>

# 1. 도입 배경 및 필요성
## 1.1 현재 시스템의 한계점 분석
### 1.1.1 현재 아키텍처의 구성 및 특징
현재 서비스는 **서비스별 인스턴스 분리 전략**을 채택하고 있다.
- Frontend 서버 (t3.small, ASG: 1~4대)
- Backend 서버 (t3.medium, ASG: 2~6대)
- AI Server (t3.small, ASG: 1~4대)
- MySQL (RDS)
- Redis (단일 EC2)
- Kafka (단일 EC2)
- Qdrant (단일 EC2)

   
**장점**
- 물리적 격리를 통한 장애 전파 방지
- 서비스별 독립적인 배포 가능
- ASG를 통한 서버 레벨 자동 확장 및 복구

현재 구조는 Docker 기반 컨테이너 배포를 적용하고 있어 실행 환경 자체는 표준화되어 있다.     

그러나 컨테이너의 **배치·확장·복구 단위가 인스턴스에 고정**되어 있어, 서비스(워크로드) 단위의 운영 표준화와 자동화를 적용하기에는 구조적 한계가 존재한다.     

특히 서비스 수가 증가하고(Frontend, Backend, AI, Cache, DB, Vector DB, Message Que 등),
각 서비스의 워크로드 특성과 운영 요구사항이 서로 달라질수록
서버(인스턴스) 중심 운영의 한계가 점차 명확해진다.

---

### 1.1.2 운영 단위의 불일치: 서버(인스턴스) vs 서비스(워크로드)
현재 운영 전제는 다음과 같다.

> 1 Service = 1 Instance Type = 1 ASG

이 구조는 초기에는 단순하고 관리가 용이하지만, 서비스별 워크로드 특성이 달라질수록 서비스를 빠르게 늘렸다 줄이는 탄력성을 확보하기 어렵다.

- **인스턴스 기반 확장**
  - 인스턴스 부팅 → 초기화(UserData) → 이미지 Pull → 헬스체크 → 라우팅 반영
  - 통상 **3~5분 소요**
- **컨테이너(워크로드) 기반 확장**
  - 동일 노드 자원 내에서 컨테이너 스케줄링·복제를 통해 **초~수십 초 단위**로 증감 가능(정책 기반 자동화)    
<br/>

이 차이로 인해 다음과 같은 문제가 발생한다.
- 짧은 이벤트성 트래픽에 대한 대응이 늦어짐
- 이벤트 종료 후에도 안전한 Scale-in이 어려워 여유 용량을 오래 유지하게 됨
- 서비스별로 서로 다른 스케일 기준을 세밀하게 반영하기 어려움

결과적으로 인스턴스 단위 확장은 서비스 조정이라기보다 **인프라 증설 작업**에 가까워지며, 운영 비용과 대응 지연으로 이어질 수 있다.

---

### 1.1.3 배포/설정 표준화의 파편화
Docker 이미지는 공통으로 사용하고 있으나, 실제 실행·운영 방식은 서비스별로 상이하여 동일한 운영 이벤트에도 대응 절차가 달라진다.

#### 1) 환경 변수 및 설정 주입 방식의 불일치
- **Frontend**
  - 클라이언트 번들에 포함되는 설정값(`NEXT_PUBLIC_*`)은 빌드 산출물에 고정되는 경우가 많아,
  - 설정 변경 시 재빌드·재배포로 이어지기 쉽다.
- **Backend / AI**
  - Parameter Store 등을 통한 런타임 주입이 가능하지만,
  - 이는 인스턴스 UserData 또는 실행 스크립트에 의존한다.
- **Redis / Qdrant**
  - 설정 파일 또는 컨테이너 옵션 직접 수정 후 수동 재시작이 필요한 경우가 많다.

→ 이로 인해 같은 설정 변경이라도 서비스별 대응 방식이 달라지고, 운영 표준 문서와 관리 포인트가 서비스 수만큼 증가한다.

#### 2) 배포·롤백 자동화 수준의 불균형
- **FE / BE / AI**
  - ASG 기반 Instance Refresh 등을 통해 비교적 자동화된 배포·롤백 가능
- **Redis / Qdrant**
  - 상태 저장(Stateful) 컴포넌트로서 단순 인스턴스 교체/복제로 운영하기 어렵고,
  - 복제, 동기화, Failover 등 추가 절차가 필요해 수동 개입 비중이 높아지기 쉽다.

→ 이로 인해 긴급 롤백이나 동시 배포 상황에서 서비스별 대응 속도가 달라지고, 전체 장애 지속 시간이 증가할 수 있다.

---

### 1.1.4 자동 복구(Self-Healing)의 한계: “서버는 정상인데 서비스는 장애”
ASG는 인스턴스 장애(다운, Status Check 실패) 복구에는 효과적이다.

그러나 인스턴스가 정상이어도 컨테이너 또는 애플리케이션만 비정상인 경우에는 일관된 자동 복구를 수행하기 어렵다.

#### 예시:
- Backend 컨테이너 OOM 종료 → EC2 인스턴스는 정상이나 서비스는 다운  
- Redis 프로세스가 살아있지만 I/O 블로킹 등으로 응답 불가 → 인스턴스 체크는 통과하나 요청은 타임아웃
    

ALB를 통해 `/health`와 같은 서비스 API 기반 헬스체크를 구성할 수는 있으나, 이는 트래픽 차단에는 효과적일 뿐 컨테이너 재시작이나 자동 복구를 수행하지는 못한다.

결과적으로 장애는 애플리케이션/서비스 레벨에서 발생하지만, 복구는 운영자의 수동 조치(SSH 접속, 컨테이너 재시작 등)에 의존하게 되고,

장애 발생부터 복구까지 걸리는 평균 시간(**MTTR: Mean Time To Recovery, 평균 복구 시간**)이 길어지는 문제가 발생한다.

→ 이는 개별 인스턴스 수준에서 설정으로 부분적인 대응은 가능하지만, 서비스별로 서로 다른 방식의 스크립트와 정책을 유지해야 하므로 운영 표준화와 일관된 자동 복구를 적용하기에는 한계가 있음을 의미한다.

<br/>

## 1.2 오케스트레이션 도구 도입의 필요성
1.1에서 살펴본 한계들은 개별 기술 선택의 문제가 아니라, 서비스(워크로드)를 인스턴스에 고정하여 운영하는 구조 자체의 한계에서 비롯된다.

컨테이너 오케스트레이션 도구는 이 문제를 서버를 관리하는 관점에서 “서비스(워크로드)를 관리하는 관점”으로 전환함으로써 해결한다.

---

### 1.2.1 운영 단위 전환의 필요성: 서버 중심 → 서비스 중심
오케스트레이션 도구의 핵심 역할은 서비스를 인프라 위에 고정하는 것이 아니라, 인프라 위에 서비스를 유연하게 배치·관리하는 것이다. 

이를 통해 다음과 같은 전환이 가능해진다.
- **운영 단위의 전환**
  - Before: 인스턴스 단위 확장/교체
  - After: 서비스(컨테이너) 단위 배치·확장·축소
- **확장 속도의 개선**
  - 인스턴스 부팅과 초기화에 의존하지 않고, 이미 확보된 노드 자원 내에서 즉시 서비스 복제 가능
- **정책 기반 운영**
  - 단순 CPU/Memory 모니터링뿐만 아니라 요청 수가 늘어나면 확장
  - “응답 불가 상태면 해당 서비스만 재시작” 와 같은 서비스별 정책 적용이 가능

→ 1.1에서 언급한 현재 본 서비스의 구조적 한계인 **느린 확장, 불안전한 Scale-in, 서비스별 상이한 스케일 기준 문제**를 해결할 수 있다.

---

### 1.2.2 배치·배포·복구의 표준화 필요성
현재 구조에서는 Docker 이미지 자체는 표준화되어 있으나, 배치·배포·복구 방식은 서비스별로 파편화되어 있다.

오케스트레이션 도구를 도입하면:

- **배치 표준화**
  - “어디에 어떻게 배치할 것인가”를 코드(YAML)로 정의
  - 이를 통해 서버 추가/변경 없이도 동일한 기준으로 재배치 가능
  - 예시 
    ```yaml
    # 모든 서비스가 동일한 방식으로 정의
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: backend
    spec:
      replicas: 3
      template:
        spec:
          containers:
          - name: backend
            image: backend:v1.2.0
    ```
        
- **배포 표준화**
  - 모든 서비스가 동일한 방식으로 배포·업데이트·롤백
  - 예시
    ```bash
    # 모든 서비스가 동일한 인터페이스로 배포/관리
    kubectl apply -f <resource>.yaml
    kubectl rollout status <resource-type>/<name>
    ```
        
- **복구 표준화**
  - 장애 발생 시 운영자 판단이 아닌 사전에 정의된 정책에 따라 자동 복구 수행

→ 이를 통해 “어떤 서비스냐”에 따라 달라지던 운영 절차를 하나의 공통 운영 모델로 수렴시킬 수 있다.

---

### 1.2.3 Self-Healing을 설정이 아닌 플랫폼 기능으로 가져오기
현재 본 서비스에서도 개별 인스턴스에 스크립트나 헬스체크를 추가해 부분적인 자동 복구는 가능하도록 설계되어 있다.

그러나 이 방식은 서비스마다 서로 다른 스크립트와 기준을 유지해야 하고 운영 복잡도가 서비스 수에 비례해 증가한다.

오케스트레이션 도구는 이를 아래와 같이 전환한다.
- 서버가 살아있는가? → 서비스가 정상 동작하는가?
- 서비스 상태를 플랫폼이 지속적으로 감시
- 비정상 상태 감지 시 해당 서비스만 자동 재시작/재배치

즉, Self-Healing을 운영자의 대응 방식이 아니라 플랫폼의 기본 동작으로 내재화할 수 있다.

→ 이는 기존 문제점이었던 MTTR을 줄이는 것뿐만 아니라, 장애 대응을 사람의 숙련도에 의존하지 않게 만든다는 점에서 중요하다.

---

### 1.2.4 오케스트레이션 도구 중 Kubernetes가 많이 고려되는 이유
오케스트레이션 도구에는 여러 선택지가 존재한다.

- **Docker Swarm**
  - Docker에서 기본 제공되는 간단한 오케스트레이션 도구
  - 설정과 사용이 단순해 소규모 환경에는 적합하지만, 서비스 수 증가와 복잡한 운영 시나리오를 다루기에는 기능적·생태계적 한계가 존재
- **Red Hat OpenShift**
  - 엔터프라이즈 환경에 특화된 관리형 Kubernetes 플랫폼
  - 강력한 보안·운영 기능을 제공하지만, 초기 비용과 Red Hat 생태계 의존성이 크다

이와 비교했을 때 Kubernetes는:

- **YAML 기반 선언형 구성**으로 배치·확장·복구 정책을 코드로 표준화 가능
- 서비스 단위의 스케일링, 복구, 배포 기능이 플랫폼 레벨에서 기본 제공
- 대규모 서비스 운영에서 사실상 표준으로 자리 잡은 생태계를 보유

→ 💡 특히 서비스 수 증가와 워크로드 이질성이 커지는 상황에서, Kubernetes는 사실상 업계 표준으로 자리 잡은 오케스트레이션 플랫폼으로서 가장 현실적인 선택지로 고려된다.

<br/>

## 1.3 구성형 쿠버네티스인 Kubeadm을 선정한 이유
우리는 서비스의 최우선 가치인 안정성을 특정 클라우드 벤더의 SLA에 전적으로 의존하지 않고, 자체적인 기술력으로 통제하기 위해 구성형 쿠버네티스 방식을 채택한다.


구분 | 관리형 (Managed) | 설치형 (Installable) | 구성형 (Configurable)
-- | -- | -- | --
대표 도구 | AWS EKS, GCP GKE, Azure AKS | Rancher (RKE), Kubespray, kOps | kubeadm (표준 부트스트랩)
제어 평면 관리<br/>(Control Plane) | 벤더 전담(사용자는 마스터 노드 접근 불가) | 사용자 관리 (자동화) | 사용자 관리 (etcd, API 서버 직접 세팅)
안정성 특징<br/>(Stability) | Control Plane 장애 원인 분석 및 조치 범위가 벤더에 의존함. | 설치 툴의 안정성에 따라 좌우됨. | 장애 시 즉각 개입 및 튜닝 가능.
설치 난이도 | 클릭 몇 번으로 설치 가능. | 설정 파일(YAML) 작성 후 명령 실행. | OS 설정부터 인증서, 네트워크까지 수동.
커스터마이징<br/>(Flexibility) | 특정 플러그인 강제, 옵션 수정 불가. | 중간툴이 지원하는 옵션 내에서 가능. | 무제한 (Full Control)커널 파라미터, etcd 튜닝 등 자유.
벤더 종속성<br/>(Lock-in) | 특정 클라우드 기능에 강하게 결합됨. | 특정 툴이나 버전에 종속될 수 있음. | (Cloud Agnostic)표준 규격으로 어디든 이식 가능.
비용 구조 | Cluster 관리비 + 리소스 비용 | 관리 서버 리소스 + (엔터프라이즈 비용) | 순수 인프라 리소스 비용만 발생.
주요 리스크 | 원인 불명의 간헐적 장애 대응 불가. | 툴 자체의 버그 발생 시 해결 난해. | 운영자의 숙련도가 낮으면 장애 빈발.


1. **인프라 주권 확보 및 재해 복구 유연성 극대화**
	- AWS EKS 등 관리형 서비스는 편의성을 제공하지만, 해당 플랫폼의 독점적 기능에 깊게 결합되는 경향이 있다. 이는 특정 리전 장애 시 타 클라우드나 온프레미스로의 신속한 이관을 저해하는 가장 큰 요소다.
		- kubeadm은 CNCF 표준을 준수해 쿠버네티스 클러스터 구축의 사실상 표준이다. 이를 통해 작성된 인프라 코드는 AWS 뿐만 아니라 GCP, Azure, IDC 등 물리적 환경에 구애 받지 않고 즉시 배포 가능하다.
		- 이는 단순한 이식성을 넘어, 특정 벤더의 대규모 장애 상황에서도 서비스 연속성을 보장할 수 있는 가장 강력한 재해 복구 전략이 된다.


2. **고부하 트래픽 대응을 위한 컨트롤 플레인 제어권 확보**
	- 관리형 서비스는 마스터 노드(Control Plane)를 블랙박스 형태로 제공한다. API 서버의 상세 파라미터나 `etcd`의 I/O 튜닝 등에 대한 접근 권한이 제한적이다.
		- 우리 서비스는 사용자에게 주기적으로 알림을 발송해 접속을 독려하는 스파이크성 트래픽 패턴을 가진다. 이 시점에는 API 서버의 요청 처리량(QPS) 제한을 풀거나, `etcd`의 스냅샷 및 압축 주기를 튜닝해야 할 필요가 있다.
		- kubeadm은 클러스터의 모든 컴포넌트에 대한 완전한 접근 권한을 제공한다. 이는 극한의 부하 상황에서 미세 튜닝을 통해 성능 병목을 해소할 수 있는 방법을 제공한다.


3. **리소스 효율화 및 아키텍처 일관성 유지**
	- 관리형 서비스는 클러스터 당 고정 비용($0.10/hour, 월 약 $73)은 단순 금액보다, 개발/프로덕션 등 다수의 환경을 구성할 때 비용 구조의 경직성을 초래한다.
		- kubeadm은 오픈소스 도구로서 라이센스 비용이 발생하지 않는다. 절감된 관리 비용은 워커 노드의 스펙업이나 이중화 구성에 재투자하여 실질적인 컴퓨팅 파워를 확보하는 데 사용한다.
		- 비용 부담 없이 개발자 로컬, CI 파이프라인, 스테이징 환경 모두를 프로덕션과 동일한 kubeadm 방식으로 구성할 수 있어, 개발자의 컴퓨터와 서버의 환경 차이 문제를 차단할 수 있다.

우리는 kubeadm을 통해 인프라 통제권을 얻은 대신, 클라우드 공급자가 제공하던 운영의 편의성을 반납했습니다. 이에 따른 운영 복잡도 증가 리스크는 다음과 같이 기술적으로 보완하려고 합니다.
- **IaC 전면 도입**: Terraform을 활용하여 클러스터 프로비저닝을 관리함으로써, 수동 구축 시 발생할 수 있는 휴먼 에러를 방지할 생각입니다.
- **자동화된 백업 체계**: 관리형 서비스가 해주던 백업을 대신하기 위해, etcd 스냅샷을 주기적으로 S3에 자동 저장하고 복구하는 파이프라인을 구축하여 데이터 안정성을 확보한다.

---

<br/>

# 2. 인프라 및 오케스트레이션 설계
## 2.1 서비스 아키텍처 다이어그램

<img width="1000" alt="kubeadm아키텍처0315" src="https://github.com/user-attachments/assets/61fd9af5-11cc-4293-90e1-5c894a34cd79" />



## 2.2 데이터 흐름
사용자 요청부터 데이터 처리, 그리고 외부 AI 연동까지의 트래픽 흐름을 3가지 핵심 경로로 정의한다.

### 2.2.1 사용자 서비스 트래픽 (Inbound Path)
사용자가 웹에 접속하여 백엔드 API를 호출하는 주 경로이다.
1. **User Access:** 사용자가 웹 도메인으로 접속 요청.
2. **CDN & DNS:** `Route 53`을 거쳐 `CloudFront`가 정적 리소스를 캐싱 처리하여 응답 속도 최적화.
3. **Load Balancing (Public):** 동적 요청은 `AWS NLB`로 전달됨. NLB는 타겟 그룹에 등록된 워커 노드(NodePort)의 부하 상태를 확인하여 정상 상태의 노드로 트래픽 분산.
4. **Cluster Entry:** NLB는 Target Type `instance` 방식으로 워커 노드의 `NodePort(30080)`로 트래픽을 전달.
5. **Gateway Routing:** NodePort로 유입된 트래픽은 `kube-proxy`를 통해 Envoy Gateway로 전달되며, Envoy Gateway가 경로(/api 등)를 분석 후 내부 Service로 라우팅.
6. **Application Processing:** `Spring Boot(BE)` 또는 `Next.js(FE)` 파드가 요청 처리. BE에서 사용자 맞춤형 스트레칭 플랜 생성이나 실시간 자세 분석 등 복잡한 인공지능 연산이 필요한 경우, 내부망을 통해 AI 파드로 비동기 요청을 전달하여 처리함.
7. **Persistence:** 데이터 저장이 필요한 경우 `Private Subnet`의 `RDS(MySQL)` 또는 캐싱을 위해 `Redis`에 접근. AI 모델이 활용하는 벡터 임베딩 데이터는 고속 유사도 검색을 위해 `Qdrant(Vector DB)`에 저장하고 조회함.

---

### 2.2.2 AI 추론 트래픽 (Outbound Path to LLM)
긴 처리 시간이 소요되는 AI 작업은 비동기 이벤트 기반 방식으로 처리한다.
1. **Aysnc Trigger:** `Core Backend`가 `FastAPI`에 분석 요청 후 즉시 응답 반환(Non-blocking).
2. **Internal RAG:** `FastAPI`는 내부적으로 사용자 데이터를 벡터화하고 Vector DB를 조회하여 프롬프트를 구성. 
3. **External Inference:** `FastAPI`가 외부 LLM 서비스(`RunPod`)를 호출.
4. **Egress:** 트래픽은 단일 NAT Gateway로 라우팅되어 인터넷 구간으로 전송.
4. **Result Callback:** `RunPod` 서버가 요청을 처리하고 LLM이 생성한 최종 응답을 지정된 엔드포인트로 전송하여 DB 갱신 및 알림 발송.

---

### 2.2.3 내부 리소스 최적화 경로
1. **VPC Endpoint:** 워커 노드에서 S3의 이미지/로그에 접근할 때는 NAT를 우회하고 `Gateway Endpoint`를 통해 AWS 내부 통신망으로 직접 연결(비용 절감 및 보안 강화).

<br/>

## 2.3 클러스터 토폴로지 및 노드 전략
### 2.3.1 노드 구성 및 역할 (Node Roles)
> 본 설계는 초기 서비스 단계에서의 비용 효율성과 운영 단순성을 고려한 구조이며, 향후 트래픽 증가와 서비스 확장에 따라 Control Plane을 3개의 AZ에 분산 배치하는 완전한 Multi-AZ 아키텍처로 확장할 수 있도록 설계하였다.

|역할|수량|배치 전략|산정 근거|
|--|--|--|--|
|Control Plane<br/>(Master Node)|3대|AZ-A, AZ-C (Multi-AZ)|• 물리적 고가용성: Kubernetes Control Plane은 etcd의 quorum 기반으로 동작하므로 최소 3개의 노드 구성이 권장된다.<br/>• 리스크 관리: Etcd 스냅샷의 주기적 S3 백업을 통해 노드 장애 시 복구 체계 수립.<br/>• 인스턴스 타입: t3.medium (2vCPU / 4GB), 상세 선정 근거 2.3.3 참조|
|Worker Node|2대|AZ-A, AZ-C (Multi-AZ)|• 물리적 고가용성: 데이터센터 화재 등 재난 상황에서 Control Plane이 일시적 읽기 전용 상태에 빠지더라도, 다른 AZ의 Worker Node가 살아남아 기존 배포된 서비스의 라우팅과 트래픽 처리를 독립적으로 지속함.<br/>• 최소 수량: 무중단(가용성 유지) 롤링 업데이트를 위한 스케줄링 여유와 장애 내성 확보 목적으로 최소 2대 권장.<br/>•인스턴스 타입: t3.large (2vCPU / 8GB), Apache Bench 기반 실측 부하테스트 근거 2.3.3 참조

---

### 2.3.2 Master Node 3대 + Worker Node 2대로 구성한 이유
> 본 클러스터 토폴로지는 초기에는 최소 구성(Master 3 + Worker 2)으로 시작한다. <br/>
> 이를 통해 단일 노드 장애에 대한 완벽한 내성을 확보하며, 특정 AZ 장애 시 Control Plane 기능이 제한되더라도 사용자 대상의 서비스 트래픽은 중단 없이 유지되도록 설계한다.
#### 1) 선택한 기본 토폴로지
본 프로젝트의 쿠버네티스 클러스터는 다음과 같은 최소 구성으로 시작한다.
- **Master Node 3대 (Control Plane)**
  - 클러스터 상태 관리 및 제어 전담
- **Worker Node 2대**
  - 실제 서비스 워크로드(Pod) 실행 담당
이 구성은 비용·운영 복잡도·확장 가능성의 균형을 고려한 최소 단위 토폴로지이다.

#### 2) Master Node를 3대로 구성한 이유
본 프로젝트는 kubeadm 기반의 구성형 쿠버네티스를 채택하여, Control Plane에 대한 직접적인 제어를 목표로 한다.

- 장애 내성 확보: 단일 Control Plane 장애 발생 시에도 API Server, Scheduler, Controller Manager가 지속적으로 동작하도록 하기 위함.
- etcd 안정성: etcd는 홀수 노드 구성이 quorum 유지에 유리하며, 3 노드는 최소 고가용성 구성이 된다.
  - 2개의 노드로 구성할 경우 하나의 노드 장애 시 quorum이 깨져 클러스터가 읽기 전용 상태로 전환될 수 있기 때문에, 최소 고가용성 구성을 위해 3개의 Control Plane 노드를 구성한다.

Control Plane의 AZ 배치 전략:
- 현재 인프라는 비용 및 운영 복잡도를 고려하여 AZ-A와 AZ-C, 2개의 AZ만을 사용한다.
- 3대의 마스터 노드(포트 6443)를 타겟으로 묶어주는 AWS Internal NLB를 구성한다.
- 이 구성은 Control Plane 자체의 고가용성 확보를 목표로 하며, AZ 전체 장애에 대한 완전한 내성을 제공하지는 않는다.
- 만약 Control Plane 노드 2개가 배치된 AZ에서 장애가 발생할 경우 etcd quorum이 상실되어 Kubernetes Control Plane은 읽기 전용 상태로 전환된다.
  - 이럴 경우, 
    - 새로운 Pod 스케줄링
    - Deployment 업데이트
    - Horizontal Scaling
    - kubectl 기반 클러스터 변경 작업
  - 등의 쓰기 작업이 일시적으로 불가능해진다.
- 하지만, 이미 실행 중인 워크로드는 Worker Node에서 계속 실행되므로 서비스 트래픽 처리는 지속된다.

리스크 대응 전략:
- etcd 스냅샷 백업: Control Plane 장애 상황에서 빠른 복구를 위해 etcd 스냅샷을 주기적으로 생성하여 S3에 저장한다.
- Control Plane 복구 절차 문서화: AZ 장애 발생 시 새로운 Control Plane Node를 다른 AZ에 추가하고 etcd snapshot을 기반으로 클러스터를 복구하는 절차를 사전에 정의한다.
- 향후 확장 계획: 서비스 트래픽 증가 및 인프라 규모 확장 시 3개의 AZ에 각각의 Control Plane을 배치해 AZ 단위 장애에도 대응 가능한 완전한 Multi-AZ Control Plane 구조로 확장할 수 있다.

#### 3) Worker Node를 2대로 구성한 이유
Worker를 2대로 구성한 이유는 즉각적인 완전 무중단/고가용성 확보를 위함이다.
- 단일 worker 구성의 한계
    - 물리적 단일 장애지점이 생겨 문제가 생길 경우 파드를 띄우지 못해 쿠버네티스의 자랑인 자가 치유 기능이 작동 불가능함.
    - 노드의 커널 업데이트, 보안 패치, 혹은 인스턴스 타입 변경을 위해 노드를 끄는 순간 서비스도 다운타임 발생.
    - AI 서버가 추론 작업을 하느라 CPU를 많이 점유하거나 메모리 누수가 발생하면 같은 노드에 있는 Spring Boot가 리소스를 할당받지 못해 응답이 느려지거나 노드 전체가 OOM에 빠지면 서비스가 중단됨.

Worker를 2대로 분리함으로써:
- 각 워커 노드를 서로 다른 가용영역에 배치함으로써, 특정 데이터센터의 장애 발생 시에도 서비스의 연속성을 보장.
- 커널 보안 패치나 인스턴스 업그레이드로 인한 노드 재부팅 시, `kubectl drain`을 통해 트래픽을 다른 노드로 우회시켜 다운타임 없는 운영이 가능.
- 롤링 업데이트 시 일시적으로 파드 수가 2배로 증가하는 상황을 수용할 수 있는 리소스 버퍼를 제공하여, 배포 중단 현상을 방지.
- 컴퓨터 리소스를 많이 소모하는 AI 추론 파드와 응답 속도가 중요한 웹 파드를 분산 배치하여, 특정 파드의 과부화가 전체 서비스 품질 저하로 이어지는 것을 방지.

→ 최소 비용으로 시작하되 향후 확장을 고려한 구조적 여지를 확보하는 것을 목표로 해 worker 2대가 최소 요구 조건이라고 판단했다.

---

### 2.3.3 노드 스펙 산정
#### 1) 부하테스트 개요

초기 인프라 스펙 산정을 위해 Apache Bench(ab)를 활용한 간이 부하테스트를 수행했다.   

Apache Bench는 Apache Software Foundation의 공식 HTTP 부하테스트 도구로,   
macOS에서 쉽게 사용할 수 있으며 단일 엔드포인트의 처리량, 응답시간, 서버 리소스 피크 측정에 업계에서 널리 활용된다.   

k6, JMeter 대비 시나리오 복잡도는 낮지만, 엔드포인트별 CPU/메모리 피크를 실측하여 초기 스펙 산정 근거로 활용하기에 적합하다고 판단했다.   

```bash
테스트 환경 및 조건
  대상 서버: dev.raisedeveloper.com (현재 운영 중인 개발 서버)
  인스턴스:  t3.medium (2vCPU / 4GB), 단일 컨테이너(Docker) 구성
  테스트 조건: -n 500 -c 50
    -n 500: 총 500건의 요청 수행
    -c 50:  동시 요청 50(concurrency 50)
```
```bash
현재 서비스 특성
  - 알림 발송 후 사용자들이 한꺼번에 접속하는 스파이크 패턴
  - 초기 서비스이지만 알림 수신 후 동시 접속 수십 명 수준은 현실적으로 발생 가능

-c 50 선택 이유
  - 동시 요청 50 = 현재 서비스 규모 대비 충분히 가능한 부하 패턴
  - 너무 낮으면(c10~20) 병목이 드러나지 않음
  - 너무 높으면(c200+) 현실과 동떨어진 수치

-n 500 선택 이유
  - c50 기준으로 각 사용자가 평균 10번 요청
  - 테스트가 너무 짧으면 순간 측정값에 불과
```

#### 2) 테스트 결과

**응답시간 및 처리량**

| 테스트 항목 | RPS | P50 | P95 | P99 | 비고 |
|--|--|--|--|--|--|
| Frontend SSR | 182.66 | 242ms | 389ms | 422ms | - |
| Backend 이메일 중복 검사 | 266.88 | 167ms | 262ms | 307ms | - |
| Backend 로그인 API | 14.58 | 3,106ms | 5,292ms | 6,730ms | 비밀번호 해싱 특성상 CPU 집약적, 의도된 동작 |

**CPU/메모리 피크 (docker stats 실측, 2vCPU / 4GB 기준 환산)**

| 테스트 항목 | CPU % | CPU 환산 | 메모리 |
|--|--|--|--|
| Frontend SSR | 76% | 1,520m | 126Mi |
| 프록시 레이어 (Nginx → Envoy Gateway 예정) | 23% | 466m | - |
| Backend 이메일 중복 검사 | 31% | 638m | 666Mi |
| Backend 로그인 API | 178% | 3,574m | 632Mi |

#### 3) 주요 발견사항

**Frontend SSR/ISR의 예상 외 CPU 집약성**    
일반적으로 프론트엔드는 정적 파일 서빙 위주로 서버 부하가 낮다고 예상하기 쉽다.  
그러나 본 서비스는 Next.js의 SSR(서버사이드 렌더링) 및 ISR을 활용하고 있어, 요청마다 서버에서 렌더링 연산이 발생한다.   

동시 요청 50 기준 CPU 1,520m을 소비했으며, 이는 Backend 이메일 중복 검사(638m)의 2.4배에 달하는 수치다.    
렌더링 완료 즉시 CPU를 반환하는 일시적 스파이크 패턴이지만, 트래픽 집중 시 CPU 병목의 주요 원인이 될 수 있다.  

#### 4) requests/limits 산정

requests와 limits 설정에 다음 두 가지 원칙을 적용했다.

- **requests**: 부하 시 실측값을 참고하되 평상시와 피크의 중간값으로 산정한다. 스케줄러가 노드 자원을 정확히 예측할 수 있도록 실제 사용 패턴에 근접하게 설정한다.
- **limits**: 피크값을 전부 수용하는 상한선이 아니라 적절한 버스트 허용 범위로 설정한다. HPA가 부하를 여러 Pod에 분산하는 구조이므로 단일 Pod가 피크를 전부 감당할 필요가 없으며, 일시적 throttling은 HPA 스케일아웃으로 보완한다.

| 서비스 | requests cpu | requests memory | limits cpu | limits memory |
|--|--|--|--|--|
| Frontend | 200m | 256Mi | 800m | 512Mi |
| Backend | 300m | 768Mi | 1,000m | 1,536Mi |
| AI Server | 200m | 256Mi | 800m | 1Gi |
| **합계** | **700m** | **1,280Mi** | **2,600m** | **3,584Mi** |

- **Frontend**: SSR/ISR 특성상 요청마다 렌더링 연산이 발생하여 CPU를 순간적으로 집중 소비한다. 렌더링 완료 즉시 CPU를 반환하는 스파이크 패턴이므로 limits는 피크 대비 낮게 설정하고 HPA 스케일아웃으로 보완한다.
- **Backend**: JVM 특성상 트래픽 증가 시 힙 메모리가 점진적으로 증가하므로 메모리 limits는 실측 대비 여유있게 설정했다. limits cpu는 비밀번호 해싱 등 순간 CPU 급증 작업을 고려했다.
- **AI Server**: 임베딩/벡터 연산 시 CPU·메모리 급증이 예상되므로 보수적으로 설정했다. 실운영 후 실측값 기반으로 조정할 예정이다.

#### 5) 워커 노드 최종 결정

**t3.large × 2대 (2vCPU / 8GB, 멀티 AZ)**    

```bash
본 서비스는 상시 고부하보다 알림 발송 후 짧은 시간 트래픽이 집중되는 스파이크 패턴을 가진다.   
평상시에 CPU 크레딧을 축적하고 피크 구간에 소진하는   
T 계열 버스터블 인스턴스의 특성이 이 패턴과 부합하며,   
M 계열 대비 비용 효율이 높고, 초기 단계에서 온디맨드 비용을 낮추는 선택이다.
```

**노드당 부하 분석**   

replica 2 기준 Pod가 워커 노드 2대에 분산되므로
노드당 각 서비스 Pod 1개씩 배치된다.
```bash
requests 합산 (노드당)
  서비스 3종  700m  + 1,280Mi
  Envoy GW  ~200m  +  ~128Mi
  시스템     ~300m  +  ~500Mi
  합계:     ~1,200m / ~1,908Mi  → 2vCPU, 8GiB내 수용

limits 합산 (노드당)
  서비스 3종  2,600m + 3,584Mi
  Envoy GW   ~500m  +  ~256Mi
  시스템      ~300m  +  ~500Mi
  합계:      ~3,400m / ~4,340Mi
```


- requests 합산 ~1,200m은 2vCPU(2,000m) 내에서 안정적으로 수용 가능하며, HPA Scale-out 시 노드 내 여유 800m으로 Pod 추가 배치가 가능하다.
- limits 합산 3,400m은 노드 용량을 초과하나, 모든 Pod가 동시에 limits까지 사용하는 상황은 현실적으로 드물다.
- 핵심 워크로드의 안정성을 위해 requests 기반으로 Burstable QoS를 의도적으로 설계하고, HPA와 순차 배포로 피크를 분산한다.
- 피크 구간에서 일시적 CPU throttling이 발생할 수 있으며, 이는 HPA 스케일아웃과 순차 배포 정책으로 완화한다.
<br/>

**운영 정책**
- 서비스별 순차 배포 (FE/BE/AI 동시 롤링 배포 금지)
- 배포 시 kubectl top nodes로 CPU 모니터링
- CPU 크레딧 고갈 또는 반복적 throttling 발생 시 t3.xlarge 업그레이드 검토

**비용**
- t3.large × 2: 대략 월 $150 수준 (서울 리전 온디맨드 기준, 리전/OS에 따라 변동)
- 업그레이드 시 t3.xlarge × 2: 대략 월 $270 수준
- 초기부터 t3.xlarge를 적용하기에는 비용 대비 효율이 낮음

> 초기 노드 스펙은 테스트 서버 기준 간이 부하 테스트 기반 추정치이며 실운영 메트릭(Prometheus/Grafana)을 기반으로 지속적으로 재조정한다.  


#### 6) 마스터 노드 최종 결정

**t3.medium × 3대 (2vCPU / 4GB, AZ-A)**

- 마스터 노드는 kube-apiserver, etcd, kube-scheduler, kube-controller-manager만 동작하며 애플리케이션 워크로드는 배치되지 않는다.    

- etcd는 클러스터 상태를 메모리에 올려두고 운영하므로 메모리 부족 시 etcd OOM으로 클러스터 전체 장애로 이어질 수 있다.


> t3.small(2GB)은 etcd와 시스템 구성요소만으로도 메모리가 빠듯하여 권장하지 않는다.    
> t3.medium(4GB)은 워커 노드 10대 이하 규모에서 컨트롤 플레인 구성요소를 안정적으로 수용할 수 있는 적정 사양이다.   

---

### 2.3.4 각 노드의 역할 정의
#### 1) Master Node (Control Plane)

Master Node는 클러스터 제어 및 상태 관리 전용 노드로 사용하며, 애플리케이션 워크로드는 배치하지 않는다.

구성 요소 및 역할:
- kube-apiserver
  - 모든 클러스터 제어 요청의 단일 진입점
  - Worker Node의 kubelet / kube-proxy와 통신
- etcd
  - 클러스터 상태, 설정, 메타데이터 저장
  - Stacked etcd 구조로 비용을 절감하고 오버엔지니어링을 피함
- kube-scheduler
  - Pod를 어떤 Worker Node에 배치할지 결정
- kube-controller-manager
  - Replica, Node 상태, Endpoint 등을 지속적으로 감시·조정
- cloud-controller-manager (CCM)
  - AWS 인프라(ALB, 노드 메타데이터)와의 연동 담당

→ Master Node는 제어 안정성과 상태 일관성에만 집중하도록 설계

#### 2) Worker Node – Application 
Worker Node는 사용자 요청을 직접 처리하는 애플리케이션 계층을 담당한다.

배치 대상:
- Frontend
- Backend
- AI Server
- Envoy Gateway

특징:
- Stateless 워크로드 위주 구성
- HPA 적용을 통한 자동 확장
- 빠른 재배포와 롤백이 중요

→ 이 노드는 외부 트래픽 유입의 중심이 되는 워커로서, Envoy Gateway → Service → Pod 흐름의 핵심 경로를 담당


#### 3) Worker Node - 공통 구성 요소
모든 Worker Node에는 다음 구성 요소가 공통으로 존재한다.
- kubelet
  - Pod 실행 및 상태 보고
- kube-proxy
  - Service 기반 네트워크 라우팅 처리
- CNI 플러그인
  - Pod 간 네트워크 연결 제공

→ 이를 통해 모든 Worker Node는 동일한 실행·통신 모델을 유지하며, 워크로드 성격에 따라 역할만 분리

---

### 2.3.5 복제 및 배치 전략 (Replica & Scheduling)
모든 주요 애플리케이션은 `Replica: 2`를 기본 원칙으로 하며, `PodAntiAffinity` 설정을 필수로 적용한다.
- Frontend (Next.js) & Backend (Spring Boot):
    - 수량: 각 2개
    - 근거:
        1. 단일 파드 장애(OOM 등) 시 즉각적인 Failover.
        2. 배포 시 사용자가 인지하지 못하게 파드를 하나씩 교체하는 롤링 업데이트 수행을 위함
    - 배치 제약: preferredDuringSchedulingIgnoredDuringExecution 옵션을 통해 다른 AZ 배치를 우선하되, HPA Scale-out 시 AZ 수 초과해도 Pending 없이 스케줄링 허용.
- AI (Fast API):
    - 수량: 2개
    - 근거: RAG 및 임베딩 작업 시 발생하는 메모리 점유와 I/O 대기 시간을 고려하여, 동시에 수행 가능한 백그라운드 작업 용량을 확보하기 위함.

<br/>
  
## 2.4 네트워크 및 보안 전략
### 2.4.1 3-Tier Network Isolation
- **Public Tier:** 외부 접점인 `ALB`, `NAT Gateway`만 배치하여 공격 표면 최소화
- **App Tier (Private):** 쿠버네티스 노드는 사설망에 격리되어 직접 접속 불가.
- **Data Tier (Private):** `RDS`, `Redis`, `Qdrant`는 가장 깊은 서브넷에 위치하며, 내부망에서도 오직 APP Tier에서의 접근만 허용.

---

### 2.4.2 Security Group (논리적 보안)
IP 기반의 방화벽 규칙 대신, 논리적 그룹 ID를 참조하는 체이닝 방식을 적용한다.
- **Worker Node SG:** Inbound 규칙에 `Source: ALB Security Group ID`만 허용 (포트 30080).
- **Database SG:** Inbound 규칙에 `Source: Worker Node Security Group ID`만 허용.
- **효과:** 내부 IP가 변경되더라도 보안 규칙을 수정할 필요가 없으며, 최소 권한 원칙을 강제해 승인된 리소스 간의 통신만 엄격하게 허용함.

<br/>

## 2.5 핵심 컴포넌트 선정 
### 2.5.1 CNI Plugin 선정
가장 많이 사용하는 Flannel, Calico, Cilium을 비교했다.

#### Flannel: L2 overlay

Flannel은 클러스터 전체를 하나의 거대한 가상 L2 스위치(MAC 주소 기반 통신)로 묶는 접근 방식이다.

- **동작 원리(VXLAN 캡슐화):** 서로 다른 노드(L3 라우팅 구간)에 있는 파드들이 마치 같은 L2 스위치에 연결되어 있는 것처럼 통신하게 만들기 위해, 원본 패킷에 VXLAN 헤더를 덧씌우는 캡슐화를 진행한다.
- **성능적 관점:** 패킷을 보내고 받을 때 캡슐화 과정이 추가되는데, 이게 전부 노드의 CPU가 처리해야 하는 부하가 된다. 트래픽이 많아지면 이 작업 자체가 막대한 CPU 오버헤드와 네트워크 지연을 유발한다.
- **네트워크 정책:** 기본적으로 L2 통신만 관장하므로, 방화벽 기능(L3/L4)을 자체적으로 제공하지 못한다.
- 설치가 가장 간편하지만, 트래픽 양이 많은 프로덕션 환경이나 정교한 보안 격리가 필요한 아키텍처에서는 한계가 있다.

#### Calico: L3 라우팅

Calico는 오버레이를 적용하는 대신, 클러스터의 모든 노드를 하나의 거대한 L3 라우터로 만드는 방식이다.

- **동작 원리(BGP 기반 L3 라우팅):** 패킷을 캡슐화하는 대신, BGP 프로토콜을 사용해 각 노드가 특정 IP가 위치해 있는 노드의 위치를 기록한 라우팅 테이블을 실시간으로 공유한다. 원본 IP 패킷 그대로 네트워크를 타기 때문에 캡슐화로 인한 오버헤드가 없다.
- **성능적 관점:** 통신 자체는 매우 빠르지만, 네트워크 보안 정책과 로드밸런싱을 리눅스 커널의 iptables에 의존한다. iptables는 규칙을 위에서부터 아래로 순차 탐색하는 구조인데, 서비스가 커지고 규칙이 늘어나면 패킷이 이 규칙을 통과하는 데 시간이 오래 걸려 CPU 사용량이 급증합니다.
- 성능과 보안 정책의 밸런스가 뛰어나 엔터프라이즈의 표준으로 사용된다. BGP에 대한 이해도가 있다면 직접 제어하는 환경에서 성능을 끌어올릴 수 있는 장점이 있다.

#### Cilium: eBPF를 통한 커널 레벨의 통신

Cilium은 단순히 라우팅을 넘어서, 리눅스 커널이 네트워크 트래픽을 처리하는 차세대 기술로 각광받고 있다.

- **동작 원리(eBPF):** 기존 CNI들이 커널의 네트워크 스택을 다 거치고 iptables까지 도달해야 트래픽을 제어했다면, Cilium은 eBPF를 사용해 패킷이 랜카드(NIC)에 도착하자마자 커널 레벨에서 목적지로 즉시 전송한다.
- **성능적 관점:** 방화벽 규칙이나 라우팅 정보를 iptables의 순차 검색이 아닌 eBPF Map(해시 테이블)에 저장한다. 규칙이 많아져도 찾는 시간은 항상 동일하여 성능 저하가 전혀 없다.
- **L7 가시성과 제어:** 단순히 IP/Port(L3/L4) 기반 제어가 아니라, L7 애플리케이션 레벨의 제어가 사이드카 프록시(Envoy 등) 없이 커널 레벨에서 가능하다.
- 극단적인 초고성능 네트워크와 마이크로서비스 간의 투명한 가시성이 보장된다. 다만 최신 리눅스 커널 스펙을 요구하고, 문제가 발생했을 때 eBPF 레벨의 트러블슈팅 난이도가 높다는 진입 장벽이 존재한다.

#### 2) Calico를 선택한 이유
성능적 관점에서 Cilium과 eBPF가 제공하는 압도적인 효율성과 Hubble을 통한 L7 가시성은 매우 매력적으로 다가온다. 하지만 우리가 Calico를 선택한 이유는 **'팀의 통제 범위'** 그리고 **'현시점의 운영 안정성'** 때문입니다.

1. **장애 대응의 난이도** 
    - 우리는 Kubeadm을 통해 클러스터 제어권을 직접 쥐고 운영하는 방식을 선택했다.
    - Calico가 의존하는 BGP와 `iptables`는 이미 레퍼런스가 방대하고 직관적인 추적이 가능하지만, eBPF는 장애 발생 시 커널 레벨의 디버깅을 요구한다.
    - 현재 우리 팀의 역량과 운영 페이즈에서는, 네트워크 장애가 발생했을 때 빠르고 확실하게 롤백이나 조치를 취할 수 있는 기술이 우선되어야 한다고 판단했다.
2. **오버엔지니어링의 방지**
    - 현재 우리 서비스의 트래픽은 Calico를 캡슐화 모드가 아닌 **BGP 기반의 Direct Routing 모드**로 최적화하는 것만으로도 충분히 레이턴시 없이 소화할 수 있는 수치이다.
    - 향후 서비스가 확장되어 마이크로서비스 간의 복잡한 L7 네트워크 제어나 mTLS 기반의 보안이 필수적으로 요구되는 시점이 온다면, 그때는 서비스 메쉬 도입과 함께 Cilium으로의 마이그레이션을 긍정적으로 검토할 계획이다.
    - 지금 당장 가장 빠른 기술보다는, 현재 우리의 비즈니스와 운영 수준에서 가장 안전하게 다룰 수 있는 기술을 선택했다.

### AWS 특성상 설정해야 하는 것

AWS EC2 인스턴스의 랜카드(ENI)에는 Source/Destination Check이라는 강력한 보안 기능이 기본으로 켜져 있다.

- **동작 원리:** EC2에서 나가는 패킷의 출발지 IP가 자신의 IP와 다르다면 패킷을 버린다.
- **파드 통신의 문제:** 워커 노드(IP: 10.0.1.10) 안에 있는 파드(IP: 192.168.1.5)가 패킷을 보낼 때, AWS 인프라는 출발지가 `192.168.1.5`인 것을 보고 "이건 EC2 IP가 아닌데?" 하고 가차 없이 패킷을 Drop해 버린다.
- **해결책:** AWS 콘솔이나 테라폼에서 EC2 인스턴스의 **Src/Dest Check 기능을 꺼야** 같은 서브넷 내에서는 오버레이 캡슐화 없이도 다이렉트 라우팅 통신이 가능해진다.

### Multi-AZ 통신의 문제점

하지만 우리가 작성한 아키텍처는 워커 노드 2대가 서로 다른 가용영역(**AZ-A, AZ-C**)에 배치되어 있다. 즉, 서브넷이 다르다.

서브넷이 달라지면 패킷이 서브넷 경계를 넘어 **AWS VPC 라우터(L3)**를 통과해야 한다.

그래서 다음과 같은 문제가 발생한다.

- 노드가 광고한 Pod CIDR route가 VPC routing table에 반영되지 않는다.
- Pod → Pod 트래픽이 다른 AZ로 갈 때 경로를 모른다.
- EC2의 Src/Dest Check를 껐더라도, AWS VPC 라우터는 우리가 쿠버네티스 내부에서 멋대로 만든 파드 IP 대역(`192.168.x.x`)을 모른다. 라우팅 테이블에 없으니 여기서 다시 패킷을 버린다.
- 결과적으로 cross-AZ pod communication이 실패한다.
- 이를 해결하려면 파드가 생성될 때마다 AWS VPC Route Table을 API로 갱신해 줘야 하는데, 이는 Kubeadm 환경에서 운영 복잡도를 극도로 높이는 안 좋은 안티 패턴이다.

#### `CrossSubnet` 모드

그래서 해결책으로 AWS에서는 "순도 100%의 Direct Routing"을 고집하지 않고, 타협안인 **`CrossSubnet` 모드**를 사용하기로 한다.

- **같은 서브넷(같은 AZ) 내의 노드 간 통신:** 캡슐화 없이 BGP 다이렉트 라우팅으로 빠른 **속도로 통신이 가능**하다.
- **다른 서브넷(다른 AZ)으로 넘어가는 통신:** AWS 라우터를 무사히 통과하기 위해 이 구간에서만 제한적으로 **VXLAN 또는 IPIP로 캡슐화**를 수행한다.
- **효과:** 성능 저하를 최소화하면서도, AWS VPC 라우팅 테이블을 건드리지 않고 Multi-AZ 고가용성 통신을 완벽하게 지원한다.

동일 AZ 내에서는 캡슐화 없는 BGP 다이렉트 라우팅으로 성능을 극대화하고, AZ 간 통신에만 선택적으로 오버레이를 적용하여 성능과 안정성의 밸런스를 확보한다.

---

### 2.5.2 Ingress Controller에서 Gateway API로: Envoy Gateway 선택
#### 1단계: 초기 설계 방향 - Nginx Ingress Controller
초기 설계에서 Nginx Ingress Controller(ingress-nginx)는 다음과 같은 이유로 검토되었다.   
- 쿠버네티스 생태계에서 가장 널리 사용된 Ingress 구현체
- 풍부한 레퍼런스와 커뮤니티
- kubeadm 환경에서 클라우드 의존성 없이 동작
- 클러스터 내부에서 트래픽 제어가 완결되는 구조

#### 2단계: 상황 변화 - ingress-nginx EOL과 Ingress API의 한계
**ingress-nginx 지원 종료**       
Kubernetes SIG-Network는 2025년 11월 ingress-nginx 프로젝트의 은퇴(retirement)를 공식 발표하였다.   
2026년 3월 이후 보안 패치 및 신규 릴리즈가 전면 중단된다.  

**Ingress API의 구조적 한계**    
ingress-nginx EOL을 계기로, 단순 구현체 교체 대신 Ingress API 자체의 한계를 검토했다.

- 기능적 한계
  - HTTP/HTTPS 라우팅만 네이티브 지원
  - TCP, UDP, gRPC는 컨트롤러별 우회 방식으로 처리
  - 트래픽 분산, 헤더 기반 라우팅 등 고급 기능은 컨트롤러별 annotation에 의존 → annotation은 표준이 아니라 구현체마다 달라 교체 시 설정 전면 재작성 필요
- 역할 분리 부재
  - 인프라 설정(포트, TLS)과 애플리케이션 라우팅(경로, 백엔드)이 하나의 Ingress 리소스에 혼재
  - 클러스터 관리자와 앱 개발자의 책임 경계 불명확
- 생태계 방향성
  - Ingress API는 안정적인 표준으로 널리 쓰이고 있지만, 확장과 표준화 방향의 신규 투자 및 생태계 혁신은 Gateway API에 집중되는 추세
  
> 단순히 ingress-nginx를 다른 Ingress 구현체로 교체하는 것은 동일한 구조적 한계를 유지하는 임시방편이다.   
> 본 프로젝트는 초기 설계 단계이므로 전환 비용 없이 처음부터 표준 방향을 선택할 수 있다.

#### 3단계: Gateway API 도입 검토
Gateway API는 Ingress API의 한계를 해결하기 위해 SIG-Network에서 설계한 차세대 쿠버네티스 네트워킹 표준이다.   
2023년 GA를 달성했으며 현재 쿠버네티스 네트워킹 기능 확장이 집중되는 영역이다.    

**Ingress API와의 핵심 차이**
```bash
Ingress API
  하나의 리소스에 모든 것이 혼재
  host, path, TLS, backend + 고급 기능은 annotation

Gateway API
  역할에 따라 3계층으로 분리
  GatewayClass  인프라 관리자: 어떤 구현체를 쓸지
  Gateway       클러스터 관리자: 포트, 프로토콜, TLS
  HTTPRoute     앱 개발자: 경로별 라우팅
```
**핵심 개선점**   
- annotation 제거: 고급 기능이 표준 리소스로 표현된다. 구현체 교체 시 HTTPRoute 등 리소스 재사용 가능
- 프로토콜 확장: HTTP뿐 아니라 TCP/UDP/gRPC를 위한 표준 리소스(…Route)를 제공
- 역할 분리: 각 계층의 담당자가 명확히 분리되어 앱 개발자가 인프라 설정에 관여하지 않아도 됨

#### 4단계: 후보군 선정
Gateway API 구현체 중 다음 기준으로 후보를 선정했다.
```bash
선정 기준
  1. Gateway API Conformant 등급 (표준 완전 준수)
  2. kubeadm 환경에서 클라우드 의존성 없이 동작
  3. 오픈소스, 상용 라이센스 비용 없음

후보 1. NGINX Gateway Fabric (NGF)  - F5/NGINX Inc.
후보 2. Envoy Gateway               - CNCF
후보 3. Traefik Proxy               - Traefik Labs
```

#### 5단계: 후보군 비교
**NGINX Gateway Fabric (NGF)**   
F5/NGINX Inc.가 만든 Gateway API 전용 구현체다.   
NGINX 엔진 기반으로 기존 ingress-nginx 운영 경험을 그대로 활용할 수 있다는 점이 핵심 포지셔닝이다.   

**장점**       
- NGINX 데이터플레인 기반으로 NGINX 운영/트러블슈팅 경험을 활용하기 용이
- Ingress-NGINX 사용자를 위한 전환 가이드가 제공되어 Gateway API로의 마이그레이션 부담을 줄일 수 있음
- 단순하고 가벼운 구성, 낮은 메모리 사용량

**단점**    
- CNCF 프로젝트가 아닌 F5 단일 벤더 주도 → 장기적으로 F5의 사업 방향에 의존
- Gateway API 표준 범위를 넘어서는 기능 사용 시 F5 고유 CRD 의존 가능성 → 표준 이식성이라는 Gateway API 도입 취지가 희석
- Rate Limiting 기본 미내장 (외부 서버 연동 필요)

<br/>

**Envoy Gateway**    
CNCF 공식 프로젝트로 Envoy Proxy를 데이터플레인으로 사용하는 Gateway API 구현체다.    

**장점**      
- 세 후보 중 유일한 CNCF 프로젝트, 다중 벤더 거버넌스
- Gateway API Conformant 등급, 표준 완전 준수
- Rate Limiting, Circuit Breaker, 타임아웃 제어를 확장 CRD(BackendTrafficPolicy 등)로 선언형으로 제공
- Prometheus 메트릭 네이티브 지원

**단점**     
- Envoy 기반 L7 proxy 동작 방식에 대한 기본 이해 필요 (라우팅, 필터 체인, 메트릭 구조 등)
- 2023년 GA로 세 후보 중 상대적으로 짧은 역사
- NGF 대비 메모리 사용량 높음

<br/>

**Traefik Proxy**    
오랫동안 널리 사용되어 온 오픈소스 구현체로 Gateway API v1.4.0 Conformant 등급을 달성했다.    

**장점**    
- 설정이 단순
- Ingress API + Gateway API 동시 지원으로 점진적 전환 가능
- Let's Encrypt 자동 TLS 갱신 내장
- 대시보드 기본 제공

**단점**
- 고급 트래픽 정책이 Traefik 고유 CRD에 의존 → Gateway API 도입 취지인 표준 이식성이 확장 과정에서 희석    
- Gateway API 지원이 세 후보 중 후발  

**6단계: 최종 선택 - Envoy Gateway**    

> 현재도 Ingress API는 활발히 사용되고 있으며 deprecated 상태가 아니다.  
> 그러나 대표 구현체인 ingress-nginx가 EOL을 맞이한 시점에서,   
> 기존 클러스터를 전환하는 것이 아닌 본 프로젝트처럼 초기 설계 단계라면 처음부터 차세대 표준인 Gateway API를 선택하는 것이 장기적으로 합리적이라고 판단했다.

**① 전체 설계 철학과의 일관성**    
세 후보 중 유일하게 CNCF 프로젝트로 다중 벤더 거버넌스 구조를 가진다. NGF는 F5, Traefik은 Traefik Labs라는 단일 벤더에 의존하는 반면, Envoy Gateway는 Google, Microsoft, AWS 등이 함께 기여한다. kubeadm을 선택한 이유인 특정 벤더 종속 탈피와 직접 연결된다.
```bash
kubeadm 선택      → 벤더 중립, 인프라 제어권 확보
Calico 선택       → 클라우드 이식성, 표준 준수
ArgoCD 선택       → 선언형 표준 방식
Envoy Gateway    → CNCF 벤더 중립, Gateway API 표준 완전 준수
```
**② 현재 모니터링 스택과의 네이티브 연동**   
현재 아키텍처는 Prometheus + Grafana 기반 모니터링을 구성하고 있다. Envoy는 프록시 레벨 메트릭(요청 수, 레이턴시, 에러율, 업스트림 상태 등)이 촘촘하고 표준적으로 노출되는 편이라, 기존 Prometheus/Grafana에 게이트웨이 계층 가시성을 추가하기 수월하다.  
```bash
Envoy Gateway
  → Envoy 메트릭이 Prometheus 포맷으로 기본 노출
  → 요청 수, 레이턴시, 에러율을 경로별/서비스별로 수집
  → 추가 설정 없이 기존 Grafana 대시보드에 통합 가능

NGF / Traefik
  → Prometheus 연동 자체는 가능하나, 동일 수준의 게이트웨이 계층 가시성 확보를 위해 별도 설정이 필요하다
```

**③ 초기 도입 비용 없이 확장 경로 확보**    
처음부터 Envoy Gateway를 도입하면 이후 필요한 기능을 구현체 교체 없이 리소스 추가만으로 해결할 수 있다.  

```bash
현재     기본 라우팅, TLS

단기     Rate Limiting
           → 알림 발송 스파이크 및 DoS 대응
           → BackendTrafficPolicy 리소스 추가만으로 적용

         카나리 배포
           → HTTPRoute weight 조정으로 구현
           → ArgoCD Rollouts 연동 시 자동화 가능

중기     Circuit Breaker
           → AI 서버 과부하 시 Backend 보호
           → 외부 LLM(RunPod) 장애 전파 차단

장기     서비스 메시 확장
           → Istio 도입 시 데이터플레인(Envoy) 동일
           → 전환 비용 최소화
```
NGF에서 Rate Limiting 등 고급 기능을 구현하려면 외부 서버 연동이 필요하고, Traefik은 벤더 고유 CRD에 의존해야 한다. Envoy Gateway는 동일한 기능을 확장 CRD(BackendTrafficPolicy 등) 선언만으로 적용할 수 있어, 구현체를 교체하지 않고 점진적으로 기능을 추가할 수 있다.

---

### 2.5.3 Helm + ArgoCD를 도입한 이유
> GitHub Actions 기반 CD만으로는 충분하지 않았던 이유

본 프로젝트는 CI 단계에서는 GitHub Actions를 유지하되 CD(배포,운영 단계)는 Helm + ArgoCD 기반의 선언형 배포 모델로 전환하였다.

이는 단순한 배포 도구 변경이 아니라, kubeadm 기반 Kubernetes를 선택한 아키텍처 방향과 강하게 결합된 결정이다.

#### 1) 선언형 상태 관리가 필요한 이유 (Script vs Desired State)
kubeadm 기반 Kubernetes를 선택했다는 것은 클러스터의 동작과 상태를 직접 통제하겠다는 선택이다.

이 선택이 의미를 가지려면 배포 모델 또한 다음 전제를 만족해야 한다.
→ “지금 무엇을 실행했는가”가 아니라 “클러스터가 어떤 상태여야 하는가”를 기준으로 운영

**스크립트 기반 배포 (Imperative)**
- “이 명령을 실행해라”
- 실행 시점의 성공/실패만 중요
- 상태가 깨져도 별도 개입 없이는 복구되지 않음
    
**선언형 배포 (Declarative)**
- “클러스터는 이 상태여야 한다”
- 현재 상태와 원하는 상태를 지속적으로 비교
- 불일치 발생 시 자동 복원(Self-Healing)
→ Kubernetes는 선언형 시스템이며, 스크립트 기반 CD는 Kubernetes가 제공하는 상태 수렴 메커니즘을 충분히 활용하지 못한다.

#### 2) ArgoCD를 선택한 이유: 운영 상태를 지속적으로 수렴시키기 위해
ArgoCD는 단순한 배포 도구가 아니라, Kubernetes 클러스터가 Git에 선언된 상태로 지속적으로 수렴되도록 만드는 상태 관리 도구이다.


ArgoCD 도입으로 다음과 같은 전환이 이루어진다.
- Git Repository
  - 클러스터의 이상적인 상태(Desired State)를 정의
- ArgoCD
  - 실제 클러스터 상태를 지속적으로 감시
  - Git 상태와 불일치 시 자동 동기화 또는 알림

이를 통해:
- 배포 성공 여부가 아닌 운영 상태의 일관성을 보장
- 수동 변경, 장애 복구, 노드 교체 이후에도 선언된 리소스 상태(Deployment, Service, Ingress 등)가 자동 복원
- kubeadm 기반 클러스터 운영에서 가장 중요한 상태 가시성 확보

→ 이는 운영자가 계속 개입해야 하는 클러스터가 아니라 스스로 정의된 상태를 유지하는 클러스터를 만드는 선택

#### 3) Helm을 함께 사용하는 이유: 서비스 단위 구성을 구조적으로 관리하기 위해
본 서비스는 다음과 같은 특성을 가진다.
- FE / BE / AI / Redis / QdrantDB 등 다수의 워크로드
- 환경(dev/stage/prod)에 따른 설정 차이
- HPA, Ingress, ConfigMap, Secret 등 다수의 Kubernetes 리소스

이러한 구성을 순수 YAML로 관리할 경우:
- 리소스 중복 증가
- 설정 누락 및 환경별 불일치 위험
- 서비스 단위 관리가 어려워짐

Helm을 도입함으로써:
- 서비스 단위로 리소스를 패키징
- values 파일을 통한 환경별 설정 분리
- 배포 단위를 파일 묶음이 아닌 서비스 단위로 관리 가능

→ Helm은 복잡도를 줄이기 위한 도구, ArgoCD는 상태를 지키기 위한 도구로 역할이 명확히 분리 가능

---

### 2.5.4 Secret 관리 전략: Sealed Secrets 선택
**1) Secret 관리의 두 가지 접근 방향** <br/>
Kubernetes Secret을 안전하게 관리하는 방식은 크게 두 가지로 나뉜다.

구분 | Git 기반 암호화 (Sealed Secrets) | 외부 저장소 기반 (ESO + SSM)
-- | -- | --
핵심 철학 | Git을 클러스터 상태의 단일 진실 원천으로 유지 | AWS를 Secret의 진실 원천으로 분리
Git에 저장되는 것 | 암호화된 SealedSecret 리소스 | "어디서 가져올지"에 대한 참조만
실제 Secret 위치 | 클러스터 내부 (복호화 후) | AWS SSM Parameter Store
Secret 갱신 방법 | kubeseal 재암호화 → Git 커밋 | AWS에서 값 변경 → 자동 동기화
Secret rotation | 수동 (kubeseal 재실행 필요) | 자동화 가능
ArgoCD 연동 | SealedSecret을 일반 리소스처럼 sync | ExternalSecret 리소스를 sync
AWS 의존성 | 없음 | IAM 필수
적합한 환경 | GitOps 중심, 클라우드 중립 | 클라우드 네이티브, Secret rotation 자동화 필요

**2) Sealed Secrets를 선택한 이유** <br/>
- GitOps 철학의 일관성
  - ArgoCD를 도입한 핵심 이유는 Git을 클러스터 상태의 단일 진실 원천(Source of Truth)으로 만드는 것이다. Sealed Secrets는 SealedSecret 리소스를 일반 Kubernetes 리소스와 동일하게 Git에 커밋하고, ArgoCD가 다른 리소스와 동일한 방식으로 sync한다.
  - Secret만 별도의 외부 저장소와 동기화 흐름을 가지는 ESO 방식과 달리, Sealed Secrets는 Secret 관리에도 동일한 GitOps 원칙이 적용된다.
```yaml
# ArgoCD가 일반 리소스와 동일하게 sync
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret             # Git에 암호화된 상태로 커밋
metadata:
  name: backend-secret
spec:
  encryptedData:
    DB_PASSWORD: AgBy3i4OJ...  # kubeseal이 클러스터 공개키로 암호화한 값
    JWT_SECRET: AgCtrNKhLq...  # 클러스터 내 컨트롤러만 복호화 가능
```

- kubeadm 선택 철학
  - 본 프로젝트는 클라우드 중립성과 클러스터 내부 완결을 핵심 가치로 kubeadm을 선택했다. CNI로 AWS VPC CNI 대신 Calico를 선택한 이유도 동일하다.
  - ESO + SSM 방식은 AWS IAM 권한 구성이 필수적으로 개입한다. kubeadm 환경에서는 IAM User 또는 Instance Profile 기반으로 구성해야 한다. Secret 관리 계층까지 AWS 의존성이 침투하는 구조가 되어, kubeadm과 Calico 선택에서 일관되게 유지해온 설계 방향과 어긋난다.

- 단일 클러스터 환경에서의 운영 적합성: ESO + SSM이 Sealed Secrets 대비 확실히 유리한 시나리오는 다음과 같다.
  - Secret rotation 자동화가 필요한 경우
  - DB dynamic credential 발급이 필요한 경우
  - 다수의 클러스터가 동일한 Secret을 공유해야 하는 경우
- 본 프로젝트는 단일 클러스터이며, 현재 단계에서 Secret rotation이나 dynamic credential이 요구되지 않는다. ESO만의 강점이 발현되는 시나리오가 아닌 현 단계에서, 추가 IAM/Instance Profile 구성 및 AWS 의존성을 높일 필요가 없다. <br/>

**3) Sealed Secrets 운영 방식** <br/>
설치
```bash
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets \
  -n kube-system --set fullnameOverride=sealed-secrets-controller
```
암호화 흐름
```bash
# 1. 일반 Secret YAML 작성 (Git에 올리지 않음)
kubectl create secret generic backend-secret \
  --from-literal=DB_PASSWORD=prod-password \
  --from-literal=JWT_SECRET=jwt-key \
  --namespace=app \
  --dry-run=client -o yaml > backend-secret.yaml

# 2. kubeseal로 암호화 → SealedSecret 생성
kubeseal --format yaml < backend-secret.yaml > backend-sealed-secret.yaml

# 3. 평문 Secret은 Git에 올리지 않도록 .gitignore에 추가
# *-secret.yaml
# !*-sealed-secret.yaml

# 4. SealedSecret만 Git에 커밋
git add backend-sealed-secret.yaml
git commit -m "feat: add backend sealed secret"

# 5. ArgoCD가 sync → 컨트롤러가 복호화 → Secret 자동 생성
```
**복호화 키 백업 (필수)** <br/>
- Sealed Secrets 컨트롤러의 개인키를 잃으면 모든 SealedSecret을 재발급해야 한다. 따라서 컨트롤러의 키는 etcd 스냅샷과 동일한 정책으로 S3에 정기 백업한다.
```bash
# 복호화 키 추출
kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key \
  -o yaml > sealed-secrets-key-backup.yaml

# S3에 백업 (etcd 스냅샷과 동일한 버킷 내 별도 경로)
aws s3 cp sealed-secrets-key-backup.yaml \
  s3://devgrow-backup/sealed-secrets/$(date +%Y%m%d)-key-backup.yaml
```

---

### 2.5.5 Redis를 쿠버네티스 환경에서 사용하기 위해 고려해야 할 것들
상태를 가지지 않는 일반적인 애플리케이션과 달리, Redis와 같은 Stateful 워크로드를 쿠버네티스에서 직접 운영하는 것은 데이터 영속성과 동기화라는 추가적인 복잡성을 수반한다. 본 프로젝트는 아래의 근거와 설계 전략을 바탕으로 Redis를 쿠버네티스 클러스터 내부에 통합한다.
#### 1) Redis를 쿠버네티스에 포함시키기로 결정한 근거

- **비용 효율성과 리소스 집적도 향상**
    - **근거:** AWS ElastiCache 같은 관리형 서비스는 편리하지만 프리미엄 비용이 붙음
    - **효과:** Kubeadm으로 구축한 워커 노드의 남는 리소스에 Redis 파드를 밀어 넣음으로써, 유휴 자원을 최소화하고 순수 인프라 비용을 절감할 수 있을 것으로 기대됨
- **쿠버네티스를 이용한 고가용성 및 자가 치유 활용**
    - **근거:** 현재 단일 EC2 Redis는 서버가 죽으면 누군가 수동으로 복구해야 하기 때문에 서비스의 다운타임이 길어지고, 백업을 진행하지 않아 기존에 저장하고 있던 데이터가 날아가는 문제가 있음
    - **효과:** K8s에 올리면 노드가 죽어도 다른 노드에서 파드를 다시 살려내며, Multi-AZ에 파드를 분산 배치하여 데이터센터 수준의 장애에도 대응할 수 있는 기반을 마련할 수 있음
- **운영 제어 평면의 단일화**
    - **근거:** 애플리케이션(Spring/Next.js)은 쿠버네티스로 배포하고, Redis는 AWS 콘솔이나 스크립트로 따로 관리한다면 운영 파편화가 발생
    - **효과:** Redis를 K8s에 올리면, 애플리케이션과 데이터 스토어의 배포, 확장, 구성 관리를 하나의 코드로 통합하는 GitOps를 실현할 수 있음

#### 2) Stateful 워크로드 구성을 위한 핵심 컴포넌트
단순 파드 복제가 아닌, 데이터의 상태와 역할을 유지하기 위해 다음과 같은 쿠버네티스 리소스와 아키텍처를 결합한다.

1. 고가용성 아키텍처를 위한 Redis Sentinel
    - 도입 근거: 본 서비스에서 Redis는 주로 단순 캐싱 및 세션 관리에 사용되므로, 데이터 샤딩이 필요한 무거운 Cluster 구조보다는 Sentinel 구조(Master 1대, Replica 2대 + Sentinel 3대)가 리소스 대비 효율적이고 합리적이다.
    - 배치 전략: 쿠버네티스 스케줄러가 Master와 Replica를 동일한 워커 노드에 배치하지 못하도록, podAntiAffinity의 topologyKey를 활용해 파드 간 물리적 AZ 격리를 강제한다.
2. StatefulSet
    - 도입 근거: 일반적인 Deployment(웹 서버)는 파드 이름과 IP가 무작위로 변경되어도 무방하지만, Redis 파드는 재시작 후에도 자신이 마스터였는지 슬레이브였는지 기억하고 동일한 데이터를 찾아가야 한다.
    - 적용 방식: StatefulSet을 사용하여 파드에 redis-0, redis-1과 같은 고정된 순번과 식별자를 부여하고, 재시작 시에도 정확히 동일한 PVC를 다시 연결하도록 구성한다.
3. Headless Service
    - 도입 근거: 쿠버네티스의 일반 Service는 트래픽을 임의의 파드로 로드밸런싱한다. 그러나 Redis Replica가 Master에게 데이터를 동기화 받으려면 반드시 특정 Master 파드와 1:1로 연결되어야 한다.
    - 적용 방식: clusterIP: None으로 설정하여 로드밸런싱을 비활성화하고, 파드별로 고유한 도메인 네임(DNS)을 부여하여 클라이언트나 노드 간 직접 통신을 보장한다.
4. 데이터 영속성을 위한 PV/PVC 및 S3 백업 전략
    - EBS 종속성 한계 극복: AWS 환경에서 aws-ebs-csi-driver를 통해 생성된 EBS 볼륨은 특정 가용영역(AZ)에 종속된다. AZ-A의 노드가 다운되어 AZ-C에서 파드가 재시작될 경우, 기존 볼륨을 가져올 수 없는 물리적 한계가 존재한다.
    - 생명주기 훅(Lifecycle Hooks) 활용:
        - preStop: 파드가 종료되기 직전, 메모리의 최신 데이터를 AOF/RDB 파일로 덤프하여 AZ에 종속되지 않는 AWS S3 객체 스토리지에 이중 백업한다.
        - initContainers: 새 파드가 기동될 때 메인 Redis 프로세스 실행 전, S3에서 가장 최신의 백업 파일을 다운로드하여 빈 PVC에 적재함으로써 데이터 유실을 최소화한다.

#### 3) 운영 고도화: 장애 복구 자동화 및 쿼럼(Quorum) 딜레마
① Split-Brain 대참사와 수동 복구의 한계
단순히 StatefulSet만 사용할 경우 다음과 같은 치명적인 문제가 발생한다.
  1. Master 노드(redis-0) 장애 시 Sentinel이 Replica를 새 Master로 승격시킴.
  2. 쿠버네티스가 죽은 redis-0 파드를 동일한 설정으로 다시 살려냄.
  3. 부활한 redis-0는 자신이 여전히 Master인 줄 알고 부팅됨 (Split-Brain 발생).
  4. 클러스터 내에 Master가 2개가 되어 트래픽이 분산되고 캐시 데이터 정합성이 붕괴됨.
이 현상을 막으려면 관리자가 직접 접속하여 redis.conf를 수정하고 REPLICAOF 명령을 내려야 하므로, 무중단 자동 복구를 달성할 수 없다.

② 복구 자동화 도구 비교 및 선정
위 문제를 사람의 개입 없이 자동화하기 위해 다음 두 가지 방식을 검토했다.
- Spotahome Redis Operator (순정 Operator 방식)
    - 특징: 클러스터에 별도의 관리자 파드(redis-operator)를 띄워 실시간 상태를 감시하고, 장애 발생 시 API를 통해 Master/Replica 설정을 직접 주입한다.
    - 단점: 아키텍처는 정석적이나, 워커 노드가 2대뿐인 환경에서 별도의 컨트롤러 파드를 띄우는 것은 리소스 낭비 및 운영 복잡도 증가를 초래한다.
- Bitnami Redis Helm Chart (스마트 쉘 스크립트 방식)
    - 특징: 파드가 기동될 때 깡통 Redis가 바로 켜지지 않고, 내장된 초기화 Bash 스크립트가 먼저 실행된다. 주변 Sentinel에게 클러스터 상태를 묻고, 자신이 구 Master였다면 스스로 설정 파일을 수정해 Replica로 강등시킨 뒤 프로세스를 시작한다.
    - 선정 근거: 별도의 오퍼레이터 파드 없이도 완벽한 자동 페일오버 처리가 가능하여 리소스 효율이 높고, 스크립트 기반이라 트러블슈팅이 직관적이다.

③ 워커 노드 2대 환경의 Quorum(다수결) 딜레마와 한계 인식
Sentinel은 스플릿 브레인을 방지하기 위해 홀수(일반적으로 3대) 구성과 다수결(Quorum)을 요구한다. 그러나 현재 본 인프라는 워커 노드가 2대이므로, 필연적으로 한 노드에 Sentinel이 2대, 다른 노드에 1대가 배치된다.
- 발생 가능한 리스크: Sentinel 2대가 떠 있는 노드가 물리적으로 다운될 경우, 살아남은 Sentinel이 1대뿐이므로 정족수(최소 2대)를 채우지 못해 자동 페일오버가 동작하지 않는다.
- 운영 정책: 단일 파드(애플리케이션 레벨) 장애 시에는 정상적으로 자동 페일오버가 동작하여 가용성을 보장한다.
  - 단, 특정 AZ나 워커 노드 전체 다운이라는 극한의 상황에서는 수동 개입이 필요할 수 있음을 인지하며, 향후 트래픽 증가에 맞춰 워커 노드를 3대 이상으로 증설하여 구조적 한계를 해소할 계획이다.

---
<br/>

# 3. 운영 및 스케일링 전략
## 3.1 워크로드 관리 객체 정의
### 3.1.1 워크로드 객체 계층 구조
쿠버네티스에서 애플리케이션을 운영하는 객체는 단일 레이어가 아니라 계층적으로 구성된다.
```bash
Deployment
  └── ReplicaSet
        ├── Pod (FE)
        ├── Pod (FE)
        └── ...

HPA
  └── Deployment.spec.replicas를 동적 조정

CA
  └── 노드 부족 시 AWS ASG를 통해 EC2 증설


ReplicaSet   → Pod 수를 선언한 값으로 유지 (가용성)
Deployment   → ReplicaSet 교체를 조율 (무중단 배포)
HPA          → Deployment.spec.replicas를 동적 조정 (탄력성)
CA           → 노드 수를 동적 조정 (인프라 탄력성)
```

### 3.1.2 ReplicaSet과 Deployment
- ReplicaSet은 지정한 수의 Pod가 항상 실행되도록 보장하는 객체다. Pod가 장애로 종료되면 즉시 새 Pod를 생성해 선언한 수를 유지한다. 단, 버전 업데이트나 배포 전략은 담당하지 않는다.<br/>
- Deployment는 ReplicaSet을 관리하는 상위 객체다. 버전 업데이트 시 구 ReplicaSet과 신 ReplicaSet을 자동으로 교체하며, 롤링 업데이트와 롤백을 조율한다. 실무에서 ReplicaSet을 직접 작성하는 경우는 거의 없으며 Deployment 선언 시 자동으로 생성된다.
```bash
Pod 장애 발생    → ReplicaSet이 즉시 새 Pod 생성
버전 업데이트     → Deployment가 구 RS → 신 RS 교체 조율
롤백 필요        → 구 RS(replicas: 0으로 보존)를 다시 활성화
```

### 서비스별 Deployment 정의
**Frontend (Next.js)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  selector:
    matchLabels:
      app: frontend

  # maxUnavailable: 0 → 업데이트 중 항상 현재 replicas 수 유지
  # maxSurge: 1       → 새 Pod를 먼저 추가 후 구 Pod 제거
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  template:
    metadata:
      labels:
        app: frontend
    spec:
      # AZ 단위 분산 배치 (preferred)
      # required와 달리 조건 불충족 시에도 스케줄링 허용
      # HPA Scale-out 시 replicas가 AZ 수를 초과해도 Pending 없음
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: [frontend]
              topologyKey: topology.kubernetes.io/zone

      containers:
      - name: frontend
        image: ghcr.io/org/devgrow-fe:1.0.0
        ports:
        - containerPort: 3000

        # NEXT_PUBLIC_ 환경변수는 빌드 타임에 이미지에 포함
        # 런타임 주입 불필요

        # 실측 기준: 평상시 134MiB
        # SSR 요청 처리 시 순간적으로 튀는 구조로 limits 2배 이상 설정
        resources:
          requests:
            cpu: "100m"
            memory: "256Mi"
          limits:
            cpu: "300m"
            memory: "512Mi"

        # Next.js SSR 기동이 빠르므로 startupProbe 불필요
        # 루트 경로(/)로 체크: 별도 헬스체크 엔드포인트 없어도 동작
        readinessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3

        # initialDelaySeconds를 readiness보다 길게 설정
        # 기동 중 불필요한 재시작 방지
        livenessProbe:
          httpGet:
            path: /
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
```

**Backend (Spring Boot)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  selector:
    matchLabels:
      app: backend

  # maxUnavailable: 0 → 업데이트 중 항상 현재 replicas 수 유지
  # maxSurge: 1       → 새 Pod 먼저 추가 후 구 Pod 제거
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  template:
    metadata:
      labels:
        app: backend
    spec:
      # AZ 단위 분산 배치 (preferred)
      # HPA Scale-out 시 replicas가 AZ 수 초과해도 Pending 없음
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: [backend]
              topologyKey: topology.kubernetes.io/zone

      containers:
      - name: backend
        image: ghcr.io/org/devgrow-be:1.0.0
        ports:
        - containerPort: 8080

        # ConfigMap (비민감 설정) + Secret (민감 정보) 전체 주입
        # 개별 key 나열 대신 envFrom으로 파일 단위 관리
        envFrom:
        - configMapRef:
            name: backend-config
        - secretRef:
            name: backend-secret

        # 실측 기준: 520MiB
        # JVM 특성상 기동 후 메모리가 점진적으로 증가
        # 트래픽 스파이크, GC 오버헤드 등 고려
        # API 처리 시 순간 튀는 구조이므로 limits 2배 이상 설정
        resources:
          requests:
            cpu: "200m"
            memory: "512Mi"
          limits:
            cpu: "800m"
            memory: "1Gi"

        # Spring Boot Actuator 엔드포인트 활용
        # /readiness: DB 연결, 외부 의존성 포함한 준비 상태 확인
        # 실패 시 Service 엔드포인트에서 제외 (트래픽 차단)
        readinessProbe:
          httpGet:
            path: /api/actuator/health/readiness
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3

        # /liveness: 애플리케이션 자체 생존 여부만 확인
        # DB 연결 실패는 liveness 실패로 처리하지 않음
        # DB 장애 시 Pod 재시작해도 해결되지 않으므로 readiness로 트래픽 차단
        livenessProbe:
          httpGet:
            path: /api/actuator/health/liveness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3

        # Spring Boot 기동 시간이 길어 startupProbe 별도 설정
        # startupProbe 통과 전까지 liveness/readiness 체크 유예
        # periodSeconds(5) × failureThreshold(30) = 최대 150초 대기
        # 150초 내 /api/actuator/health 응답하면 정상 기동으로 판단
        startupProbe:
          httpGet:
            path: /api/actuator/health
            port: 8080
          periodSeconds: 5
          failureThreshold: 30
```

**AI Server (FastAPI)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-server
spec:
  selector:
    matchLabels:
      app: ai-server

  # maxUnavailable: 0 → 업데이트 중 항상 현재 replicas 수 유지
  # maxSurge: 1       → 새 Pod 먼저 추가 후 구 Pod 제거
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  template:
    metadata:
      labels:
        app: ai-server
    spec:
      # AZ 단위 분산 배치 (preferred)
      # HPA Scale-out 시 replicas가 AZ 수 초과해도 Pending 없음
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: [ai-server]
              topologyKey: topology.kubernetes.io/zone

      containers:
      - name: ai-server
        image: ghcr.io/org/devgrow-ai:1.0.0
        ports:
        - containerPort: 8000

        # ConfigMap (비민감 설정) + Secret (민감 정보) 전체 주입
        envFrom:
        - configMapRef:
            name: ai-server-config
        - secretRef:
            name: ai-server-secret

        # 실측 기준: 75MiB
        # AI 서버 특성 상 요청 시 벡터 연산으로 메모리 급증 가능
        # Qdrant 연동 추가 시 메모리 사용량 증가 예상
        # 초기값은 보수적으로 설정 후 실사용 패턴 파악 후 조정 예정
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "800m"
            memory: "1Gi"

        # FastAPI(uvicorn) 기동은 빠른 편
        # startupProbe 없이 initialDelaySeconds로 충분
        # 단, 모델/벡터DB 초기 연결 고려해 다른 서비스보다 길게 설정
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 5
          failureThreshold: 3

        # liveness initialDelaySeconds를 readiness보다 여유있게 설정
        # 초기 모델 로딩 중 불필요한 재시작 방지
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
```

### 3.1.4 Service 정의
클러스터 내부 통신은 ClusterIP 타입으로 고정한다. 외부 트래픽 진입은 Envoy Gateway가 전담하므로 Service는 내부 라우팅 역할만 담당한다.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 3000

---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080

---
apiVersion: v1
kind: Service
metadata:
  name: ai-server-svc
spec:
  type: ClusterIP
  selector:
    app: ai-server
  ports:
  - port: 80
    targetPort: 8000
```

---
<br/>

## 3.2 오토스케일링 전략(HPA + CA)
### 3.2.1 스케일링 레이어 전체 구조
```bash
1. HPA가 임계값 초과 감지
   → Deployment replicas 증가 요청

2. 노드 자원이 충분하면
   → 새 Pod 즉시 스케줄링 (수십 초)

3. 노드 자원이 부족하면
   → Pod Pending 상태
   → CA가 감지, ASG에 노드 추가 요청
   → 새 노드 합류 후 Pending Pod 배치 (3~5분)
```

### 3.2.2 HPA 적용
> 전제 조건: Metrics Server <br/>
HPA는 Metrics Server가 수집한 CPU/Memory 사용량을 기반으로 동작한다. Metrics Server가 없으면 HPA가 메트릭을 읽지 못해 동작하지 않는다.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 정상 동작 확인
kubectl top nodes
kubectl top pods -n app
```
```bash
HPA는 15초마다 메트릭을 수집해 다음 공식으로 필요한 replicas를 계산한다.
필요 replicas = ceil(현재 replicas × (현재 메트릭값 / 목표 메트릭값))

예시
  현재 replicas: 2, 목표 CPU: 60%, 현재 CPU: 90%
  필요 replicas = ceil(2 × (90/60)) = ceil(3.0) = 3
  → Deployment replicas 2 → 3으로 조정
```

### ⚠️ ArgoCD와 HPA 충돌 문제
HPA를 적용할 때 ArgoCD와 함께 사용한다면 충돌을 반드시 처리해야 한다. <br/>
**문제 상황** <br/>
1. HPA가 트래픽 증가 감지 → Deployment.spec.replicas를 2 → 4로 변경
2. ArgoCD가 다음 Sync 주기에 감지 "Git에는 replicas: 2인데 클러스터는 4다 → OutOfSync"
→ Deployment.spec.replicas를 다시 2로 덮어씀
3. HPA가 다시 4로 올림 → ArgoCD가 다시 2로 내림 → 무한 반복, 스케일아웃 불가 <br/>

**해결 방법** <br/>
replicas 필드 제거만으로는 부족한 이유가 있다.
- replicas 필드를 제거해도 ArgoCD는 최초 Sync 시 replicas를 기본값(1)으로 설정하고 이후 HPA가 변경한 값을 ArgoCD가 여전히 감지
- ignoreDifferences까지 설정해야 ArgoCD가 /spec/replicas 변경을 아예 무시 → HPA가 독립적으로 replicas를 관리 가능    

    
첫째, Deployment 매니페스트에서 replicas 필드를 제거한다.
```yaml
# 잘못된 방법
spec:
  replicas: 2        # ArgoCD가 이 값을 기준으로 덮어씀
  selector:
    matchLabels:
      app: backend

# 올바른 방법
spec:
  # replicas 필드 제거 → HPA가 전적으로 관리
  selector:
    matchLabels:
      app: backend
```
둘째, ArgoCD Application 리소스에 ignoreDifferences를 추가한다.
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: devgrow-app
spec:
  # ... 기존 설정 ...

  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas  # 이 필드의 차이는 OutOfSync로 판단하지 않음
```
```bash
적용 후 동작

HPA가 replicas 변경
  → ArgoCD: /spec/replicas 무시 (ignoreDifferences)
  → Sync 상태: Synced 유지
  → 충돌 없음

Git에서 이미지 태그 변경 후 Push
  → ArgoCD: image 변경은 정상 감지
  → Sync 실행: 이미지만 업데이트
  → replicas는 HPA가 관리하는 값 유지
```

### 3.2.3 서비스별 HPA 정의

### Scale-out/in 공통 원칙

서비스별 HPA 정의 전에 공통으로 적용되는 동작 원칙을 먼저 정리한다.
```bash
Scale-out (확장): 빠르게
  트래픽 스파이크에 즉시 대응
  stabilizationWindowSeconds: 0

Scale-in (축소): 천천히
  일시적 트래픽 감소에 즉각 반응하지 않음
  flapping(확장/축소 반복) 방지
  stabilizationWindowSeconds: 300 이상
```
**Frontend HPA**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend

  minReplicas: 2   # Multi-AZ 보장을 위해 최소 2
  maxReplicas: 6

  metrics:
  # Next.js SSR은 요청마다 서버사이드 렌더링 발생 → CPU 바운드
  # CPU 단일 지표로 충분
  # Backend보다 낮게 설정해 빠르게 반응
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0   # 즉시 확장
      policies:
      - type: Pods
        value: 2
        periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300 # 5분 안정화 후 축소
      policies:
      - type: Pods
        value: 1
        periodSeconds: 60
```
**Backend HPA**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend

  minReplicas: 2
  maxReplicas: 8

  metrics:
  # CPU와 Memory 동시 감시
  # 둘 중 하나라도 임계값 초과 시 Scale-out
  # JVM 특성상 메모리 사용량도 함께 감시 필요
  # 여러 metric을 정의한 경우 각 metric이 계산한 desired replicas 중 가장 큰 값이 최종 replicas로 선택된다.
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0   # 즉시 확장
      policies:
      - type: Pods
        value: 2
        periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300 # 5분 안정화 후 축소
      policies:
      - type: Pods
        value: 1
        periodSeconds: 60
```
**AI Server HPA**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ai-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-server

  minReplicas: 2
  maxReplicas: 4  # 처리 시간이 길어 Scale-out 효과가 제한적
                  # 비동기 큐 병행으로 보완

  metrics:
  # AI 서버는 메모리 집약적 작업
  # CPU보다 Memory 기준이 더 적합
  # 단, VPA 병행 적용 시 CPU 기반으로 변경 필요
  # (Memory 기반 HPA + VPA 동시 사용 시 충돌 가능)
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 60

  behavior:
    scaleUp:
      # AI 서버 기동 시간 고려해 즉시 확장보다 1분 관찰 후 확장
      stabilizationWindowSeconds: 60
      policies:
      - type: Pods
        value: 1
        periodSeconds: 60
    scaleDown:
      # 처리 중인 요청 보호를 위해 축소 조건을 보수적으로 설정
      stabilizationWindowSeconds: 600 # 10분 안정화 후 축소
      policies:
      - type: Pods
        value: 1
        periodSeconds: 120
```

### 3.2.4 CA (Cluster Autoscaler)
### CA가 필요한 이유
HPA가 Pod를 늘리더라도 노드 자원이 부족하면 Pod는 Pending 상태로 멈춘다. CA는 이 상황을 감지해 AWS ASG에 노드 추가를 요청하고, 새 노드가 합류하면 Pending Pod가 배치된다.

```bash
HPA Scale-out 요청
  → 노드 자원 부족 → Pod Pending
  → CA 감지 (10초 주기)
  → ASG desired capacity 증가
  → EC2 부팅 → kubeadm join → 노드 합류
  → Pending Pod 배치
  → 총 소요 시간: 3~5분

Scale-in (노드 축소)
  → 특정 노드가 10분 이상 자원 여유 지속
  → CA가 해당 노드 drain (Pod를 다른 노드로 이동)
  → ASG desired capacity 감소
  → EC2 종료
```

```bash
kubeadm 환경에서의 특수성
- EKS와 같은 관리형 서비스가 아니라 직접 수동으로 구성해줘야 하는 부분들이 조금 더 복잡하다.

  1. cloud-controller-manager 수동 설치
     AWS API와 쿠버네티스를 연결하는 브릿지 -> 없으면 CA가 AWS ASG를 조작할 수 없음

  2. kubelet cloud-provider 플래그 설정
     모든 노드에 --cloud-provider=external 추가
     kubeadm join 시 설정 필요

  3. IAM Role 수동 구성 -> CA가 ASG를 조작할 권한

  4. ASG 태그 수동 추가 -> CA가 관리 대상 ASG를 식별하는 태그

  5. CA Helm 설치
```

### ASG 콜드 스타트 문제와 대안
CA의 가장 큰 단점은 노드 추가에 시간이 5분가량 소요된다는 점이다. EC2 부팅 시간이 병목이며, 이 시간 동안 Pending Pod는 트래픽을 처리하지 못한다.
```bash
트래픽 급증 시나리오
  HPA Scale-out 요청 (수십 초)
  → 노드 자원 부족 → Pod Pending
  → CA가 EC2 추가 요청
  → EC2 부팅 + kubeadm join (3~5분)
  → 그동안 트래픽 처리 불가
```

이를 완화하기 위해 Warm Pool을 적용한다.

**대안: Warm Pool (웜풀)**

ASG Warm Pool은 미리 EC2를 부팅해서 대기 상태로 유지하는 기능이다. CA가 노드 추가를 요청하면 새로 부팅하는 대신 대기 중인 EC2를 즉시 투입한다.
```bash
일반 ASG
  CA 요청 → EC2 부팅(2~3분) → kubeadm join(1~2분) → 완료

Warm Pool 적용
  CA 요청 → 대기 EC2 투입 → kubeadm join(1~2분) → 완료
  EC2 부팅 시간 제거 → 총 소요 1~2분으로 단축

비용
  - 대기 중인 EC2는 stopped 상태로 유지 가능
  - stopped 상태: EBS 스토리지 비용만 발생 (EC2 컴퓨팅 비용 없음)
  → 1개 대기 시 월 EBS 비용만 추가 (약 $1~2 수준)
```

> Warm Pool 외 버퍼 Pod 방식도 존재하나 현재 서비스 규모에서는 적용하지 않는다.

### CA 구성 단계
kubeadm 환경에서 CA 동작을 위해 다음 다섯 가지를 구성한다.
```
1. IAM Policy
   Worker Node Role에 ASG 조작 권한 추가
   (DescribeAutoScalingGroups, SetDesiredCapacity 등)

2. ASG 태그
   CA가 관리 대상 ASG를 자동 식별하기 위한 태그 추가
   k8s.io/cluster-autoscaler/enabled: "true"
   k8s.io/cluster-autoscaler/devgrow-cluster: "owned"

3. cloud-controller-manager
   AWS API와 쿠버네티스를 연결하는 브릿지
   EKS는 기본 내장, kubeadm은 Control Plane에 DaemonSet으로 별도 설치

4. kubelet cloud-provider 플래그
   모든 노드 kubeadm join 시 --cloud-provider=external 적용
   노드가 AWS 환경임을 쿠버네티스에 인식시킴

5. CA Helm 설치
   autoDiscovery로 ASG 태그 기반 자동 탐색
   balance-similar-node-groups: true  → AZ 간 노드 수 균등 유지
   scale-down-delay-after-add: 10m   → 추가 직후 즉시 축소 방지
   scale-down-unneeded-time: 10m     → 10분 여유 지속 시에만 축소
```


---
<br/>

## 3.3 장애 대응 및 배포 전략
### 3.3.1 배포 전략

#### 기본 전략: 롤링 업데이트
모든 서비스의 기본 배포 전략은 롤링 업데이트다. 이미 3.1.3 Deployment 정의에서 strategy 필드로 선언했으며, 배포 시 별도 명령 없이 자동으로 동작한다.
```bash
배포 흐름 (replicas: 2 기준)

초기 상태:  [v1] [v1]
Step 1:   [v1] [v1] [v2 기동 중]   maxSurge: 1로 새 Pod 추가
Step 2:   [v1] [v1] [v2 준비 완료] readinessProbe 통과
Step 3:   [v1]      [v2 준비 완료] 구 Pod 1개 제거
Step 4:   [v1] [v2 기동 중] [v2]   두 번째 새 Pod 추가
Step 5:        [v2] [v2]           구 Pod 제거 완료

# 배포 진행 상태 확인
kubectl rollout status deployment/backend -n app

# Pod 교체 과정 실시간 확인
kubectl get pods -n app -w


롤링 업데이트 중 새 Pod의 readinessProbe가 계속 실패하면 업데이트가 멈추고 기존 Pod가 트래픽을 계속 처리한다. 서비스 중단 없이 실패 상태가 유지되므로 이 시점에 롤백하면 안전하게 복구할 수 있다.
```

> 확장 전략: 카나리 배포   
> 카나리 배포는 새 버전을 전체 트래픽의 일부에만 먼저 적용하고 문제가 없으면 점진적으로 비율을 높이는 방식이다.    > API 스펙 변경, DB 스키마 변경 등 위험도가 높은 배포에 적합하다.   
> 현재 단계에서는 적용하지 않는다. 안정적인 운영을 위해 롤링 업데이트를 기본으로 유지하며, 향후 트래픽이 증가하거나 배포 위험도가 높아지는 시점(DB + kafka 등 추가)에 도입을 검토한다.     
```bash
도입 시 구현 방향
  Envoy Gateway HTTPRoute weight 활용
  backendRefs에 stable/canary 두 Service를 weight로 분배
  ArgoCD Rollouts 연동으로 자동화 가능
```

### 3.3.2 롤백 전략

Deployment는 업데이트 시 구 ReplicaSet을 삭제하지 않고 replicas: 0으로 보존한다. 롤백 시 이 ReplicaSet을 다시 활성화하는 방식으로 동작한다.

현재 아키텍처는 ArgoCD로 배포를 관리하므로 롤백도 Git을 통해 처리한다. kubectl rollout undo로 클러스터 상태를 직접 되돌리더라도 ArgoCD가 다음 Sync 시 Git 상태로 덮어쓰므로 롤백이 유지되지 않는다.

**롤백 절차**
```bash
1. Git에서 image.tag를 이전 버전으로 수정 후 Push
   image.tag: "1.0.0"  # 1.1.0 → 1.0.0으로 복구

2. ArgoCD가 변경 감지 후 자동 Sync
   또는 ArgoCD UI에서 Sync 수동 트리거

3. 롤백 완료 확인
   kubectl rollout status deployment/backend -n app
```

> Git 기반 롤백은 롤백 이력이 commit으로 남아 언제, 왜 롤백했는지 추적이 가능하다.

### 3.3.3 PodDisruptionBudget (PDB)
CA Scale-in이나 노드 유지보수(kubectl drain) 시 Pod가 강제 종료될 수 있다. PDB는 이 상황에서 최소 가용 Pod 수를 보장한다.
```bash
PDB 없을 때
  replicas: 2인 상태에서 CA가 노드 drain
  → 해당 노드의 Pod 2개가 동시에 종료될 수 있음
  → 순간적으로 서비스 중단 가능

PDB 있을 때 (minAvailable: 1)
  첫 번째 Pod 종료 시도 → 1개 남아있으므로 허용
  두 번째 Pod 종료 시도 → 0개가 되므로 차단
  → 다른 노드에 새 Pod가 뜰 때까지 대기
  → 서비스 중단 없음
```
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: frontend

---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: backend

---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: ai-server-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: ai-server

# minAvailable: 1은 HPA로 replicas가 늘어나도 항상 최소 1개를 보장한다. minReplicas: 2로 설정했으므로 정상 운영 중에는 항상 1개 이상이 유지된다.
```

### 3.3.4 etcd 자동 백업 전략
마스터 노드의 완전한 붕괴에 대비하여 클러스터의 두뇌인 etcd 스냅샷을 S3에 자동 백업한다.
- **구현 방식:** Kubernetes `CronJob` 리소스를 활용하여 매일 새벽 3시에 백업 파드를 실행.
- **동작 흐름:**
  1. CronJob 파드가 마스터 노드의 etcd 인증서를 마운트하여 `etcdctl snapshot save` 실행.
  2. 생성된 스냅샷 파일을 `aws s3 cp` 명령어를 통해 S3 버킷으로 업로드.

---
<br/>

# 4. 상세 기술 명세
## 4.1 클러스터 프로비저닝 명세
### 4.1.1 기본 전제 및 사전 설정

본 클러스터는 kubeadm 기반으로 구축되며, Control Plane 3대 + Worker 2대(멀티 AZ)로 시작한다.

모든 노드는 Private Subnet에 위치하며, 외부 트래픽은 ALB → NodePort(30080) → Envoy Gateway 흐름으로 유입된다.

### 1) 노드 공통 사전 작업(전 노드)

- OS: Ubuntu 24.04 LTS (예시)
- Runtime: containerd
- Swap 비활성화
- 커널 파라미터(브릿지/포워딩) 적용
- Kubernetes 패키지 설치(kubelet/kubeadm/kubectl) 및 버전 고정

```bash
# Swap off
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 필요한 커널 모듈
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# 네트워크 포워딩
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl --system
```

---

### 4.1.2 kubeadm init (Master Node)

### 1) Control Plane 초기화 명령

아래는 예시이며, 실제 구축 환경에서는 Pod CIDR / Service CIDR / ControlPlaneEndpoint를 설계값으로 확정한다.

- 설명: 1번 마스터 노드가 생성한 클러스터 인증서(CA 등)를 2번, 3번 마스터 노드가 똑같이 가져야 한다. 이를 위해 `init` 할 때 `--upload-certs` 옵션을 주어 인증서를 임시로 K8s 내부 저장소에 올리고, 2/3번 마스터는 `--control-plane` 옵션과 함께 이 인증서를 내려받으며 조인해야 합니다.

첫 번째 마스터 노드에서 실행한다. HA 구성을 위해 `--upload-certs` 옵션을 반드시 포함해야 한다.

```bash
sudo kubeadm init \
  --kubernetes-version=v1.31.4 \
  --pod-network-cidr=192.168.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --apiserver-advertise-address=<FIRST_MASTER_PRIVATE_IP> \
  --control-plane-endpoint=<AWS_INTERNAL_NLB_DNS>:6443 \
  --upload-certs
```

### 2) kubectl 사용 설정

```bash
mkdir -p $HOME/.kube
sudocp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3) Worker Join 토큰 발급
명령어 실행 후 출력되는 결과에서 다음 두 가지 Join 커맨드를 반드시 복제해둔다.
- 마스터 노드용 Join 커맨드 (`--control-plane` 및 `--certificate-key` 포함)
- 워커 노드용 Join 커맨드

```bash
kubeadm token create --print-join-command
```

예시 출력:

```bash
kubeadm join <AWS_INTERNAL_NLB_DNS>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --control-plane --certificate-key <CERT_KEY>
```
---

### 4.1.3 kubeadm join (Worker Node)
나머지 2대의 마스터 노드에서 실행하여 Control Plane 정족수를 3대로 확장한다.
```bash
sudo kubeadm join <AWS_INTERNAL_NLB_DNS>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --control-plane --certificate-key <CERT_KEY>
```

---

### 4.1.4 kubeadm join (Worker Node)

각 워커 노드는 동일한 Join 커맨드를 실행하여 클러스터에 편입한다.

```bash
sudo kubeadm join <CONTROL_PLANE_DNS_OR_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

---

### 4.1.5 CNI 설치 (Calico)

본 클러스터는 클라우드 이식성 + NetworkPolicy 활용을 위해 Calico를 사용한다.

- Calico v3.28+ 부터는 Operator 기반 설치가 공식 권장 방식

```bash
# 방법1(교재)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/calico.yaml

# 방법2(권장) - Operator 설치: Custom Resource 설정 가능
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml

# 2. Custom Resource 설정 예시
cat <<EOF | kubectl apply -f -
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Enabled  # BGP 활성화 (문서에서 언급한 BGP 사용)
    ipPools:
    - cidr: 192.168.0.0/16  # kubeadm init의 --pod-network-cidr과 일치
      encapsulation: VXLANCrossSubnet   # 같은 AZ는 BGP, 다른 AZ는 VXLAN 캡슐화
      natOutgoing: Enabled
      nodeSelector: all()
EOF
```

> 운영 환경에서는 Calico의 IPPool / encapsulation(VXLAN/IPIP) 정책은 클러스터 규모/네트워크 환경에 맞춰 명시적으로 고정한다.

---

### 4.1.6 AWS Cloud Controller Manager (CCM) 설치
Kubeadm 환경에서 AWS의 자원(Node 정보, ASG 등)을 제어하기 위해 필수적으로 설치한다.
- 사전 조건: 모든 노드의 kubelet 실행 옵션에 `--cloud-provider=external`이 추가되어 있어야 하며, Master 노드의 IAM Role에 AWS 자원 조회 권한이 있어야 한다.

```bash
helm repo add aws-cloud-controller-manager https://kubernetes.github.io/cloud-provider-aws
helm repo update
helm install aws-ccm aws-cloud-controller-manager/aws-cloud-controller-manager \
  -n kube-system
```

---

### 4.1.7 Envoy Gateway 설치

Envoy Gateway는 Gateway API 표준 기반으로 클러스터 내부에서 트래픽 제어를 완결하기 위해 도입한다.   
본 구성에서는 외부 트래픽 진입을 위해 Gateway Service를 NodePort로 노출한다.   

```bash
# 1. Gateway API CRD 설치 (Envoy Gateway 설치 전 필수)
kubectl apply -f https://github.com/envoyproxy/gateway/releases/download/v1.2.0/install.yaml

# 2. Envoy Gateway Helm 설치
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.2.0 \
  -n envoy-gateway-system --create-namespace

# 3. GatewayClass 생성 (Envoy Gateway를 구현체로 등록)
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
EOF

# 4. Gateway 생성 (NodePort로 외부 트래픽 수신)
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: eg
  namespace: envoy-gateway-system
spec:
  gatewayClassName: eg
  listeners:
  - name: http
    protocol: HTTP
    port: 80
  - name: https
    protocol: HTTPS
    port: 443
EOF
```

---

### 4.1.8 ArgoCD 설치 (GitOps)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

> 배포는 Git에 선언된 Desired State를 기준으로 수행하며, 클러스터 상태는 ArgoCD가 지속적으로 수렴시킨다.

<br/>

## 4.2 주요 오브젝트 매니페스트 
### 4.2.1 네임스페이스/서비스 구성 요약

구분 | Namespace | 주요 리소스 | 비고
-- | -- | -- | --
Gateway | envoy-gateway-system | envoy-gateway controller, GatewayClass | NodePort 30080/30443
GitOps | argocd | argocd-server, repo-server, application-controller | Git 기반 상태 수렴
App | app | FE/BE/AI Deployment, Service, HPA, Ingress | 서비스 본체

### 4.2.2 컨테이너 이미지/포트/환경변수 요약
> 실제 값은 운영 환경에 맞게 확정하고, 민감 값은 Secret으로 관리한다.

워크로드 | 이미지(예시) | Container Port | Service Type | 비고
-- | -- | -- | -- | --
Frontend(Next.js) | ghcr.io/org/devgrow-fe:1.0.0 | 3000 | ClusterIP | 정적 리소스는 CloudFront 캐싱
Backend(Spring) | ghcr.io/org/devgrow-be:1.0.0 | 8080 | ClusterIP | API(/api) 처리
AI(FastAPI) | ghcr.io/org/devgrow-ai:1.0.0 | 8000 | ClusterIP | RunPod 호출 / 비동기 처리

환경변수 관리 원칙:

- 일반 설정: ConfigMap
- 민감 값(DB password, JWT secret): Secret
- 운영별 분기(dev/prod): Helm `values.yaml`로 분리

---
<br/>