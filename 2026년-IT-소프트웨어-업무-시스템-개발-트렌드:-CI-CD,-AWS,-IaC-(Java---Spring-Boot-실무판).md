# 2026년 IT 소프트웨어 업무 시스템 개발 트렌드: CI/CD, AWS, IaC (Java / Spring Boot 실무판)

2026년 기준 기업 업무 시스템 개발은 **AI 에이전트 통합, 이벤트 기반 서버리스, GitOps 및 코드형 인프라(IaC) 표준화**를 중심으로 재편되고 있습니다. 과거처럼 사람이 수동으로 서버를 세팅하거나 단순 빌드·배포만 자동화하는 단계를 넘어, AI가 생성한 코드와 인프라 변경 사항을 자동으로 검증·통제하는 운영 체계가 핵심입니다.

## 1. CI/CD: GitHub Actions 중심의 재편과 AI 코드 검증 병목 해소

* **도구 점유율 변화.** JetBrains의 2026년 조사에서 DevOps 실천 개발자의 **83.4%**가 CI/CD 파이프라인을 운영하며, 조직별 도구 사용률은 **GitHub Actions(47%)**, GitLab CI(32%), Jenkins(28%), Azure DevOps Server(15%), TeamCity(10%), AWS CodePipeline / CodeBuild(7%) 순입니다.
* **Pipeline as Code와 OIDC 보안.** UI에 배포 절차를 직접 설정하는 방식 대신 YAML 등으로 파이프라인을 코드화해 Git으로 버전 관리하는 방식이 표준입니다. AWS 연동 시에는 장기 액세스 키를 저장소에 보관하는 안티패턴을 피하고 **OIDC(OpenID Connect)** 기반 임시 자격 증명을 사용합니다.
* **AI 코드 증가에 따른 품질 게이트 강화.** AI 코딩 도구로 PR(Pull Request) 생성 속도가 빨라지면서 실행 대기열 지연과 검증 부담이 커졌습니다. 정적 분석·취약점 스캔, 핵심 모듈 테스트 커버리지 기준(예: 70~80%) 미달 시 병합 차단, 위험도에 따른 운영 배포 수동 승인 단계가 기본 게이트로 자리 잡았습니다.
* **관측성(Observability) 표준화.** 벤더 중립 표준인 **OpenTelemetry**를 애플리케이션과 CI/CD 파이프라인에 적용해 메트릭·로그·트레이스를 통합 수집하는 흐름이 강합니다.

## 2. AWS: 에이전틱 AI의 상용화와 이벤트 기반 서버리스 확장

* **프로토타입에서 운영 단계로 넘어간 에이전틱 AI.** 단순 질의응답 챗봇을 넘어 AI 에이전트가 사내 지식 베이스(RAG)와 업무 API를 호출해 다단계 작업을 수행합니다. AWS는 운영 에이전트의 보안·거버넌스를 위한 **Amazon Bedrock AgentCore**와 AI 평가·관측 도구인 **Amazon CloudWatch Omni**를 제공하고 있으며, 도구별로 최소 권한(least-privilege) 경계를 두는 설계가 권장됩니다.
* **이벤트 기반 서버리스 아키텍처.** AWS Lambda 단일 함수 수준을 넘어 `API Gateway -> Lambda -> Bedrock -> DynamoDB` 동기 흐름과, `S3` 업로드 시 `EventBridge`가 `Lambda`를 호출해 임베딩 생성·문서 인덱싱을 비동기로 처리하는 구성이 업무 시스템의 기본 패턴으로 쓰입니다.
* **컨테이너와 AI 네이티브 개발 흐름.** 런타임 제어가 필요한 업무 워크로드는 **Amazon ECS**나 **Amazon EKS**로 운영합니다. 개발 과정에서는 **AWS MCP Server**와 Agent Toolkit을 활용해 코딩 에이전트가 최신 AWS 문서와 보안 규칙을 참조하며 작업하고, 배포 전 IaC 자동 스캔을 거칩니다.

## 3. IaC: 라이선스 다변화, 범용 언어 확산, GitOps 결합

2025년 12월 10일 **CDK for Terraform(cdktf)** 지원 종료 이후, 실무에서는 선언형 HCL 계열과 범용 프로그래밍 언어 계열로 선택지가 뚜렷하게 나뉩니다.

| 구분 | Terraform | OpenTofu | AWS CDK | Pulumi |
| :--- | :--- | :--- | :--- | :--- |
| **라이선스** | BSL 1.1 (상업적 제한) | MPL 2.0 (오픈소스) | CloudFormation 기반 | Apache 2.0 |
| **작성 언어** | HCL | HCL (호환) | TypeScript, Python, Java, C#, Go | TypeScript, Python, Go, C#, Java, YAML |
| **상태(State) 관리** | Local, S3, GCS, Terraform Cloud | Local, S3, GCS 등 Terraform 백엔드 호환 | CloudFormation 스택 (무료) | Local, S3, GCS, Pulumi Cloud |
| **단위 테스트** | 제한적 (Go 기반 Terratest 등) | Terraform과 동일 | 언어 생태계 활용 | 네이티브 지원 (Jest, pytest, go test) |
| **주요 강점** | 가장 넓은 기존 모듈·채용 수요 | Linux Foundation 산하 1.12.0 안정판, 드롭인 대체 | AWS 단일 환경에 높은 효율 | 조건문·반복문 등 범용 언어 표현력 |

* **운영 안전장치와 보안 스캔.** 상태 파일(`tfstate`)을 로컬에 두지 않고 S3 같은 원격 백엔드에 보관하며(OpenTofu는 S3 네이티브 State 잠금과 외부 키 암호화 지원), 비밀 값은 AWS Secrets Manager로 분리하고 `tflint`나 `checkov`로 배포 전 정적 검증을 수행합니다.
* **GitOps와 AI 연동.** Git 저장소를 목표 상태의 단일 기준으로 삼아 실제 인프라를 계속 맞추는 **GitOps**가 보편화되었고, `hashicorp/terraform-mcp-server`처럼 AI 에이전트가 모듈 레지스트리와 워크스페이스에 직접 접근해 변경 계획을 검토하는 워크플로도 확산 중입니다.

## 4. Java / Spring Boot 실무 템플릿

### 4-1. GitHub Actions CI/CD 파이프라인 (Gradle + OIDC + Amazon ECR/ECS)

장기 AWS 액세스 키 없이 OIDC로 임시 자격 증명을 발급받고, 테스트 검증 후 컨테이너 이미지를 빌드해 Amazon ECR 푸시 및 Amazon ECS 서비스를 갱신하는 기본 골격입니다.

```yaml
name: Spring Boot CI/CD (AWS OIDC + ECS)

on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]

permissions:
  id-token: write
  contents: read

env:
  AWS_REGION: ap-northeast-1
  ECR_REPOSITORY: order-service
  ECS_CLUSTER: prod-app-cluster
  ECS_SERVICE: order-service

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Test and Check Coverage
        run: ./gradlew test jacocoTestCoverageVerification

  deploy:
    needs: build-and-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Trigger ECS rolling deployment
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE \
            --force-new-deployment
```

### 4-2. IaC 템플릿 (OpenTofu / Terraform 호환 HCL: S3 원격 백엔드 + ECR + Secrets Manager)

상태 파일은 S3 원격 백엔드(네이티브 잠금 `use_lockfile = true` 및 암호화)에 저장하고, Spring Boot DB 접속 정보 등 민감 값은 Secrets Manager로 분리하는 최소 구성입니다.

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "s3" {
    bucket       = "company-iac-state-prod"
    key          = "spring/order-service/terraform.tfstate"
    region       = "ap-northeast-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-northeast-1"
}

resource "aws_ecr_repository" "spring_app" {
  name                 = "order-service"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_secretsmanager_secret" "spring_db" {
  name = "prod/order-service/datasource"
}
```
