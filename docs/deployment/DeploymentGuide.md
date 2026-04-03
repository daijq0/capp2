# 社区商户自定义APP平台 — 部署运维文档

> **版本**: v1.0
> **日期**: 2026-04-01
> **文档状态**: 正式发布
> **编制依据**: RequirementsDocument.md、design.md

---

## 目录

- [1. 部署架构](#1-部署架构)
- [2. 环境规划](#2-环境规划)
- [3. 容器化部署](#3-容器化部署)
- [4. Kubernetes部署](#4-kubernetes部署)
- [5. CI/CD流水线](#5-cicd流水线)
- [6. 监控告警](#6-监控告警)
- [7. 日志管理](#7-日志管理)
- [8. 备份恢复](#8-备份恢复)
- [9. 运维手册](#9-运维手册)

---

## 1. 部署架构

### 1.1 生产环境部署架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              用户访问                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CDN 层                                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                        │
│  │ CDN节点-北京 │  │ CDN节点-上海 │  │ CDN节点-广州 │                        │
│  └─────────────┘  └─────────────┘  └─────────────┘                        │
│  静态资源缓存：图片、CSS、JS、视频                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              接入层                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      负载均衡 (SLB/ALB)                              │   │
│  │                     4层 LB + 7层 LB                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                        │
│  │   Nginx    │  │   Nginx    │  │   Nginx    │                        │
│  │   Node 1   │  │   Node 2   │  │   Node 3   │                        │
│  └─────────────┘  └─────────────┘  └─────────────┘                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Kubernetes 集群                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        Ingress Controller                             │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │
│  │ API Gateway │ │ API Gateway │ │ API Gateway │ │ API Gateway │         │
│  │   Pod 1     │ │   Pod 2     │ │   Pod 3     │ │   Pod 4     │         │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘         │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │                         业务服务 Pods                                │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐        │ │
│  │  │用户服务 │ │商品服务 │ │订单服务 │ │支付服务 │ │营销服务 │        │ │
│  │  │ x3 Pod  │ │ x3 Pod  │ │ x5 Pod  │ │ x3 Pod  │ │ x3 Pod  │        │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘        │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │                         中间件 Pods                                  │ │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                     │ │
│  │  │   Nacos     │ │   Redis     │ │  RabbitMQ   │                     │ │
│  │  │  Cluster    │ │  Cluster    │ │  Cluster    │                     │ │
│  │  └─────────────┘ └─────────────┘ └─────────────┘                     │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              数据层                                        │
│  ┌─────────────────────────┐  ┌─────────────────────────┐                 │
│  │      MySQL 集群         │  │      Redis 集群         │                 │
│  │  ┌─────┐  ┌─────┐      │  │  ┌─────┐  ┌─────┐      │                 │
│  │  │主库 │  │从库 │ x2   │  │  │Master│ │Slave│ x2   │                 │
│  │  └─────┘  └─────┘      │  │  └─────┘  └─────┘      │                 │
│  └─────────────────────────┘  └─────────────────────────┘                 │
│  ┌─────────────────────────┐  ┌─────────────────────────┐                 │
│  │   Elasticsearch 集群    │  │      OSS 存储           │                 │
│  │   3 Node Cluster        │  │   图片/视频/文件         │                 │
│  └─────────────────────────┘  └─────────────────────────┘                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 部署规模规划

| 环境 | 配置 | 数量 | 说明 |
|------|------|------|------|
| **开发环境 (DEV)** | | | |
| K8s Master | 4C8G | 1 | 开发测试 |
| K8s Worker | 4C8G | 2 | 服务部署 |
| MySQL | 4C8G | 1 | 单实例 |
| Redis | 2C4G | 1 | 单实例 |
| **测试环境 (TEST)** | | | |
| K8s Master | 4C8G | 1 | 功能测试 |
| K8s Worker | 4C16G | 3 | 服务部署 |
| MySQL | 4C16G | 2 | 主从 |
| Redis | 4C8G | 3 | 哨兵模式 |
| **生产环境 (PROD)** | | | |
| K8s Master | 8C16G | 3 | 高可用 |
| K8s Worker | 8C32G | 10+ | 服务部署 |
| MySQL | 16C64G | 4 | 双主双从 |
| Redis | 8C32G | 6 | 集群模式 |
| Elasticsearch | 8C32G | 3 | 集群 |

---

## 2. 环境规划

### 2.1 环境配置表

| 配置项 | 开发环境 | 测试环境 | 生产环境 |
|-------|---------|---------|---------|
| 域名 | *.dev.example.com | *.test.example.com | *.example.com |
| 数据库 | community_dev | community_test | community_prod |
| Redis DB | 0-3 | 0-3 | 0-15 |
| 日志级别 | DEBUG | INFO | INFO |
| JVM内存 | 512M | 1G | 2G-4G |
| Pod副本数 | 1 | 2 | 3-5 |
| 自动扩缩容 | 否 | 是 | 是 |

### 2.2 服务端口规划

| 服务名称 | 容器端口 | NodePort | 说明 |
|---------|---------|----------|------|
| api-gateway | 8080 | 30080 | API网关 |
| user-service | 8081 | - | 用户服务 |
| merchant-service | 8082 | - | 商户服务 |
| product-service | 8083 | - | 商品服务 |
| order-service | 8084 | - | 订单服务 |
| payment-service | 8085 | - | 支付服务 |
| member-service | 8086 | - | 会员服务 |
| marketing-service | 8087 | - | 营销服务 |
| nacos | 8848 | 30848 | 配置中心 |
| mysql | 3306 | 30306 | 数据库 |
| redis | 6379 | 30379 | 缓存 |
| rabbitmq | 5672/15672 | 30672/30673 | 消息队列 |

### 2.3 资源配额规划

```yaml
# Kubernetes 资源配额
# 开发环境
resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"

# 测试环境
resources:
  requests:
    cpu: "200m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"

# 生产环境
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "2000m"
    memory: "4Gi"
```

---

## 3. 容器化部署

### 3.1 Dockerfile 规范

#### 后端服务 Dockerfile

```dockerfile
# backend/Dockerfile
# 构建阶段
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /app
COPY pom.xml .
COPY src ./src

RUN apk add --no-cache maven && \
    mvn clean package -DskipTests

# 运行阶段
FROM eclipse-temurin:17-jre-alpine

# 安装必要工具
RUN apk add --no-cache curl tzdata && \
    cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && \
    echo "Asia/Shanghai" > /etc/timezone && \
    apk del tzdata

# 创建非root用户
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# 从构建阶段复制jar包
COPY --from=builder /app/target/*.jar app.jar

# 设置权限
RUN chown -R appuser:appgroup /app

USER appuser

# JVM参数
ENV JAVA_OPTS="-Xms512m -Xmx1024m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
ENV SPRING_PROFILES_ACTIVE="prod"

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

EXPOSE 8080

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -Dspring.profiles.active=$SPRING_PROFILES_ACTIVE -jar app.jar"]
```

#### 前端服务 Dockerfile

```dockerfile
# frontend/admin/Dockerfile
# 构建阶段
FROM node:18-alpine AS builder

WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile

COPY . .
RUN pnpm build

# 运行阶段
FROM nginx:alpine

# 复制构建产物
COPY --from=builder /app/dist /usr/share/nginx/html

# 复制nginx配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/ || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 3.2 Docker Compose 开发环境

```yaml
# deploy/docker/docker-compose.dev.yml
version: '3.8'

services:
  # MySQL
  mysql:
    image: mysql:8.0
    container_name: community-mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root123}
      MYSQL_DATABASE: community_db
      TZ: Asia/Shanghai
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ../../scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis
  redis:
    image: redis:7.0-alpine
    container_name: community-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # RabbitMQ
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    container_name: community-rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: admin123
    ports:
      - "5672:5672"
      - "15672:15672"
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 30s
      timeout: 10s
      retries: 5

  # Nacos
  nacos:
    image: nacos/nacos-server:v2.2.3
    container_name: community-nacos
    environment:
      MODE: standalone
      SPRING_DATASOURCE_PLATFORM: mysql
      MYSQL_SERVICE_HOST: mysql
      MYSQL_SERVICE_PORT: 3306
      MYSQL_SERVICE_DB_NAME: nacos
      MYSQL_SERVICE_USER: root
      MYSQL_SERVICE_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root123}
    ports:
      - "8848:8848"
      - "9848:9848"
    depends_on:
      mysql:
        condition: service_healthy

  # MinIO (本地对象存储)
  minio:
    image: minio/minio
    container_name: community-minio
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
    command: server /data --console-address ":9001"

volumes:
  mysql_data:
  redis_data:
  rabbitmq_data:
  minio_data:
```

---

## 4. Kubernetes部署

### 4.1 Namespace 配置

```yaml
# deploy/k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: community
  labels:
    name: community
    environment: production
```

### 4.2 ConfigMap 配置

```yaml
# deploy/k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: community-config
  namespace: community
data:
  SPRING_PROFILES_ACTIVE: "prod"
  SPRING_CLOUD_NACOS_SERVER_ADDR: "nacos.community:8848"
  SPRING_CLOUD_NACOS_NAMESPACE: "community-prod"
  SPRING_REDIS_HOST: "redis-master.community"
  SPRING_REDIS_PORT: "6379"
  SPRING_DATASOURCE_URL: "jdbc:mysql://mysql-master.community:3306/community_db?useUnicode=true&characterEncoding=utf8&useSSL=false"
  SPRING_RABBITMQ_HOST: "rabbitmq.community"
  SPRING_RABBITMQ_PORT: "5672"
```

### 4.3 Secret 配置

```yaml
# deploy/k8s/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: community-secret
  namespace: community
type: Opaque
stringData:
  SPRING_DATASOURCE_USERNAME: "root"
  SPRING_DATASOURCE_PASSWORD: "your_password"
  SPRING_REDIS_PASSWORD: "your_redis_password"
  JWT_SECRET: "your_jwt_secret"
  WECHAT_APP_ID: "your_wechat_app_id"
  WECHAT_APP_SECRET: "your_wechat_app_secret"
  ALIPAY_APP_ID: "your_alipay_app_id"
  ALIPAY_PRIVATE_KEY: "your_alipay_private_key"
```

### 4.4 Deployment 配置

```yaml
# deploy/k8s/deployments/order-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: community
  labels:
    app: order-service
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: order-service
        version: v1
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/actuator/prometheus"
    spec:
      serviceAccountName: community-service
      containers:
        - name: order-service
          image: registry.example.com/community/order-service:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              name: http
          envFrom:
            - configMapRef:
                name: community-config
            - secretRef:
                name: community-secret
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2000m"
              memory: "4Gi"
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          volumeMounts:
            - name: logs
              mountPath: /app/logs
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: logs
          emptyDir: {}
        - name: tmp
          emptyDir: {}
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values:
                        - order-service
                topologyKey: kubernetes.io/hostname
```

### 4.5 Service 配置

```yaml
# deploy/k8s/services/order-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: community
  labels:
    app: order-service
spec:
  type: ClusterIP
  ports:
    - port: 8080
      targetPort: 8080
      protocol: TCP
      name: http
  selector:
    app: order-service
---
apiVersion: v1
kind: Service
metadata:
  name: order-service-headless
  namespace: community
  labels:
    app: order-service
spec:
  type: ClusterIP
  clusterIP: None
  ports:
    - port: 8080
      targetPort: 8080
      protocol: TCP
      name: http
  selector:
    app: order-service
```

### 4.6 HPA 自动扩缩容

```yaml
# deploy/k8s/hpa/order-service.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
  namespace: community
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 2
          periodSeconds: 15
      selectPolicy: Max
```

### 4.7 Ingress 配置

```yaml
# deploy/k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: community-ingress
  namespace: community
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-window: "1m"
spec:
  tls:
    - hosts:
        - api.example.com
        - admin.example.com
      secretName: community-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080
    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-web
                port:
                  number: 80
```

---

## 5. CI/CD流水线

### 5.1 GitLab CI 配置

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - build
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
  DOCKER_REGISTRY: "registry.example.com"
  IMAGE_PREFIX: "community"

# 代码检查
lint:
  stage: lint
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn spotless:check
  only:
    - merge_requests
    - develop
    - main

# 单元测试
test:
  stage: test
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn test
    - mvn jacoco:report
  coverage: '/Total.*?([0-9]{1,3})%/'
  artifacts:
    reports:
      junit: backend/**/target/surefire-reports/TEST-*.xml
      coverage_report:
        coverage_format: jacoco
        path: backend/**/target/site/jacoco/jacoco.xml
  only:
    - merge_requests
    - develop
    - main

# 构建后端镜像
build-backend:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker login -u $DOCKER_USER -p $DOCKER_PASSWORD $DOCKER_REGISTRY
    - cd backend
    - |
      for service in community-*/; do
        service_name=$(basename $service)
        image_tag="${DOCKER_REGISTRY}/${IMAGE_PREFIX}/${service_name}:${CI_COMMIT_SHA:0:8}"
        docker build -t $image_tag -f Dockerfile $service
        docker push $image_tag
      done
  only:
    - develop
    - main

# 构建前端镜像
build-frontend:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker login -u $DOCKER_USER -p $DOCKER_PASSWORD $DOCKER_REGISTRY
    - cd frontend/admin
    - docker build -t ${DOCKER_REGISTRY}/${IMAGE_PREFIX}/admin-web:${CI_COMMIT_SHA:0:8} .
    - docker push ${DOCKER_REGISTRY}/${IMAGE_PREFIX}/admin-web:${CI_COMMIT_SHA:0:8}
  only:
    - develop
    - main

# 部署到开发环境
deploy-dev:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context dev-cluster
    - |
      for service in community-*/; do
        service_name=$(basename $service)
        kubectl set image deployment/$service_name $service_name=${DOCKER_REGISTRY}/${IMAGE_PREFIX}/${service_name}:${CI_COMMIT_SHA:0:8} -n community
      done
  environment:
    name: development
    url: https://dev.example.com
  only:
    - develop

# 部署到生产环境
deploy-prod:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl config use-context prod-cluster
    - |
      for service in community-*/; do
        service_name=$(basename $service)
        kubectl set image deployment/$service_name $service_name=${DOCKER_REGISTRY}/${IMAGE_PREFIX}/${service_name}:${CI_COMMIT_SHA:0:8} -n community
      done
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
```

### 5.2 Jenkins Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    pipeline: community
spec:
  containers:
    - name: maven
      image: maven:3.9-eclipse-temurin-17
      command: ['sleep', '99d']
    - name: docker
      image: docker:24
      command: ['sleep', '99d']
      volumeMounts:
        - name: docker-sock
          mountPath: /var/run/docker.sock
  volumes:
    - name: docker-sock
      hostPath:
        path: /var/run/docker.sock
'''
        }
    }

    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        IMAGE_PREFIX = 'community'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Lint') {
            steps {
                container('maven') {
                    dir('backend') {
                        sh 'mvn spotless:check'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                container('maven') {
                    dir('backend') {
                        sh 'mvn test'
                    }
                }
            }
            post {
                always {
                    junit 'backend/**/target/surefire-reports/TEST-*.xml'
                }
            }
        }

        stage('Build & Push') {
            steps {
                container('docker') {
                    script {
                        docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-credentials') {
                            dir('backend') {
                                sh """
                                    for service in community-*/; do
                                        service_name=\$(basename \$service)
                                        docker build -t ${DOCKER_REGISTRY}/${IMAGE_PREFIX}/\${service_name}:${BUILD_NUMBER} -f Dockerfile \$service
                                        docker push ${DOCKER_REGISTRY}/${IMAGE_PREFIX}/\${service_name}:${BUILD_NUMBER}
                                    done
                                """
                            }
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        input 'Deploy to production?'
                    }
                    sh 'kubectl set image ...'
                }
            }
        }
    }

    post {
        success {
            dingtalk(
                robot: 'jenkins-robot',
                type: 'MARKDOWN',
                title: '构建成功',
                text: ["## 构建成功\n- 项目: ${env.JOB_NAME}\n- 构建: #${env.BUILD_NUMBER}\n- 分支: ${env.BRANCH_NAME}"]
            )
        }
        failure {
            dingtalk(
                robot: 'jenkins-robot',
                type: 'MARKDOWN',
                title: '构建失败',
                text: ["## 构建失败\n- 项目: ${env.JOB_NAME}\n- 构建: #${env.BUILD_NUMBER}\n- [查看详情](${env.BUILD_URL})"]
            )
        }
    }
}
```

---

## 6. 监控告警

### 6.1 Prometheus 配置

```yaml
# deploy/k8s/monitoring/prometheus.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s

    alerting:
      alertmanagers:
        - static_configs:
            - targets:
              - alertmanager:9093

    rule_files:
      - /etc/prometheus/rules/*.yml

    scrape_configs:
      # Kubernetes 服务发现
      - job_name: 'kubernetes-pods'
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
            action: replace
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
            target_label: __address__
          - action: labelmap
            regex: __meta_kubernetes_pod_label_(.+)
          - source_labels: [__meta_kubernetes_namespace]
            action: replace
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            action: replace
            target_label: pod

      # MySQL Exporter
      - job_name: 'mysql'
        static_configs:
          - targets: ['mysql-exporter:9104']

      # Redis Exporter
      - job_name: 'redis'
        static_configs:
          - targets: ['redis-exporter:9121']

      # RabbitMQ Exporter
      - job_name: 'rabbitmq'
        static_configs:
          - targets: ['rabbitmq:15692']
```

### 6.2 告警规则

```yaml
# deploy/k8s/monitoring/alert-rules.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
  namespace: monitoring
data:
  alert-rules.yml: |
    groups:
      - name: community-alerts
        rules:
          # 服务可用性告警
          - alert: ServiceDown
            expr: up == 0
            for: 1m
            labels:
              severity: critical
            annotations:
              summary: "服务不可用"
              description: "服务 {{ $labels.job }} 实例 {{ $labels.instance }} 已宕机超过1分钟"

          # CPU使用率告警
          - alert: HighCPUUsage
            expr: |
              100 * (1 - rate(container_cpu_usage_seconds_total{container!=""}[5m])
              / on(container, pod) kube_pod_container_resource_limits{resource="cpu"})
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "CPU使用率过高"
              description: "Pod {{ $labels.pod }} CPU使用率超过80%"

          # 内存使用率告警
          - alert: HighMemoryUsage
            expr: |
              100 * (container_memory_working_set_bytes{container!=""}
              / on(container, pod) kube_pod_container_resource_limits{resource="memory"})
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "内存使用率过高"
              description: "Pod {{ $labels.pod }} 内存使用率超过85%"

          # JVM堆内存告警
          - alert: JVMMemoryHigh
            expr: |
              100 * (jvm_memory_used_bytes{area="heap"}
              / jvm_memory_max_bytes{area="heap"})
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "JVM堆内存使用率过高"
              description: "服务 {{ $labels.application }} JVM堆内存使用率超过85%"

          # 接口响应时间告警
          - alert: HighLatency
            expr: |
              histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m])) > 1
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "接口响应时间过长"
              description: "P95响应时间超过1秒"

          # 错误率告警
          - alert: HighErrorRate
            expr: |
              100 * sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
              / sum(rate(http_server_requests_seconds_count[5m])) > 5
            for: 5m
            labels:
              severity: critical
            annotations:
              summary: "接口错误率过高"
              description: "5xx错误率超过5%"

          # MySQL连接数告警
          - alert: MySQLTooManyConnections
            expr: |
              100 * (mysql_global_status_threads_connected / mysql_global_variables_max_connections) > 80
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "MySQL连接数过多"
              description: "MySQL连接数使用率超过80%"

          # Redis内存告警
          - alert: RedisHighMemory
            expr: |
              100 * (redis_memory_used_bytes / redis_memory_max_bytes) > 80
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "Redis内存使用率过高"
              description: "Redis内存使用率超过80%"
```

### 6.3 Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Community Platform Overview",
    "panels": [
      {
        "title": "请求QPS",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(http_server_requests_seconds_count[1m])) by (application)",
            "legendFormat": "{{ application }}"
          }
        ]
      },
      {
        "title": "响应时间(P95)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[5m])) by (le, application))",
            "legendFormat": "{{ application }}"
          }
        ]
      },
      {
        "title": "错误率",
        "type": "graph",
        "targets": [
          {
            "expr": "100 * sum(rate(http_server_requests_seconds_count{status=~\"5..\"}[5m])) by (application) / sum(rate(http_server_requests_seconds_count[5m])) by (application)",
            "legendFormat": "{{ application }}"
          }
        ]
      },
      {
        "title": "订单量",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(order_created_total)",
            "legendFormat": "总订单"
          }
        ]
      },
      {
        "title": "支付金额",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(payment_amount_total)",
            "legendFormat": "总金额"
          }
        ]
      }
    ]
  }
}
```

---

## 7. 日志管理

### 7.1 ELK Stack 配置

```yaml
# deploy/k8s/logging/elasticsearch.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: elasticsearch
  namespace: logging
spec:
  serviceName: elasticsearch
  replicas: 3
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
        - name: elasticsearch
          image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
          ports:
            - containerPort: 9200
              name: http
            - containerPort: 9300
              name: transport
          env:
            - name: cluster.name
              value: "community-cluster"
            - name: discovery.seed_hosts
              value: "elasticsearch-0,elasticsearch-1,elasticsearch-2"
            - name: cluster.initial_master_nodes
              value: "elasticsearch-0,elasticsearch-1,elasticsearch-2"
            - name: ES_JAVA_OPTS
              value: "-Xms4g -Xmx4g"
          resources:
            requests:
              cpu: "1000m"
              memory: "8Gi"
            limits:
              cpu: "2000m"
              memory: "8Gi"
          volumeMounts:
            - name: data
              mountPath: /usr/share/elasticsearch/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Gi
```

### 7.2 Logstash 配置

```ruby
# deploy/k8s/logging/logstash.conf
input {
  beats {
    port => 5044
  }
}

filter {
  # JSON解析
  if [fields][log_type] == "application" {
    json {
      source => "message"
      target => "log"
    }

    # 解析时间
    date {
      match => ["[log][timestamp]", "ISO8601", "yyyy-MM-dd HH:mm:ss.SSS"]
      target => "@timestamp"
    }

    # 添加字段
    mutate {
      add_field => {
        "application" => "%{[log][application]}"
        "level" => "%{[log][level]}"
        "traceId" => "%{[log][traceId]}"
      }
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "community-%{[fields][env]}-%{+YYYY.MM.dd}"
  }
}
```

### 7.3 日志收集配置

```yaml
# deploy/k8s/logging/fluent-bit.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         1
        Log_Level     info
        Daemon        off
        Parsers_File  parsers.conf

    [INPUT]
        Name              tail
        Tag               kube.*
        Path              /var/log/containers/*.log
        Parser            docker
        DB                /var/log/flb_kube.db
        Mem_Buf_Limit     5MB
        Skip_Long_Lines   On
        Refresh_Interval  10

    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
        Merge_Log           On
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On

    [OUTPUT]
        Name            forward
        Match           *
        Host            logstash
        Port            5044

  parsers.conf: |
    [PARSER]
        Name        docker
        Format      json
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L
        Time_Keep   On
```

---

## 8. 备份恢复

### 8.1 MySQL 备份脚本

```bash
#!/bin/bash
# scripts/backup-mysql.sh

# 配置
MYSQL_HOST="mysql-master.community"
MYSQL_USER="backup"
MYSQL_PASSWORD="${MYSQL_BACKUP_PASSWORD}"
BACKUP_DIR="/data/backup/mysql"
RETENTION_DAYS=7

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份文件名
BACKUP_FILE="${BACKUP_DIR}/community_$(date +%Y%m%d_%H%M%S).sql.gz"

# 执行备份
mysqldump -h $MYSQL_HOST -u $MYSQL_USER -p$MYSQL_PASSWORD \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --all-databases | gzip > $BACKUP_FILE

# 检查备份是否成功
if [ $? -eq 0 ]; then
  echo "[$(date)] Backup successful: $BACKUP_FILE"

  # 上传到OSS
  # aliyun oss cp $BACKUP_FILE oss://community-backup/mysql/
else
  echo "[$(date)] Backup failed!"
  exit 1
fi

# 清理过期备份
find $BACKUP_DIR -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete

echo "[$(date)] Cleanup completed"
```

### 8.2 Redis 备份脚本

```bash
#!/bin/bash
# scripts/backup-redis.sh

REDIS_HOST="redis-master.community"
REDIS_PORT=6379
BACKUP_DIR="/data/backup/redis"
RETENTION_DAYS=7

mkdir -p $BACKUP_DIR

# 触发RDB快照
redis-cli -h $REDIS_HOST -p $REDIS_PORT BGSAVE

# 等待快照完成
sleep 10

# 复制RDB文件
BACKUP_FILE="${BACKUP_DIR}/redis_$(date +%Y%m%d_%H%M%S).rdb"
redis-cli -h $REDIS_HOST -p $REDIS_PORT --rdb $BACKUP_FILE

if [ $? -eq 0 ]; then
  echo "[$(date)] Redis backup successful: $BACKUP_FILE"
else
  echo "[$(date)] Redis backup failed!"
  exit 1
fi

# 清理过期备份
find $BACKUP_DIR -name "*.rdb" -mtime +$RETENTION_DAYS -delete
```

### 8.3 Kubernetes 备份 (Velero)

```bash
# 安装 Velero
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.7.0 \
  --bucket community-velero-backup \
  --secret-file ./credentials-velero \
  --backup-location-config region=cn-beijing \
  --snapshot-location-config region=cn-beijing

# 创建定时备份
velero schedule create daily-backup --schedule="0 2 * * *"

# 创建备份
velero backup create manual-backup --include-namespaces community

# 恢复备份
velero restore create --from-backup manual-backup
```

---

## 9. 运维手册

### 9.1 日常运维检查清单

```
每日检查项：
□ 检查各服务运行状态
□ 检查错误日志
□ 检查告警信息
□ 检查备份任务执行情况
□ 检查存储空间使用情况

每周检查项：
□ 检查系统资源使用趋势
□ 检查数据库慢查询
□ 检查安全日志
□ 检查证书有效期
□ 检查监控告警规则

每月检查项：
□ 检查系统容量规划
□ 检查备份恢复演练
□ 检查安全漏洞扫描
□ 检查系统版本更新
□ 检查运维文档更新
```

### 9.2 故障排查手册

#### 服务启动失败

```bash
# 1. 检查Pod状态
kubectl get pods -n community
kubectl describe pod <pod-name> -n community

# 2. 查看Pod日志
kubectl logs <pod-name> -n community --previous

# 3. 检查事件
kubectl get events -n community --sort-by='.lastTimestamp'

# 4. 检查配置
kubectl get configmap -n community
kubectl get secret -n community

# 5. 检查资源限制
kubectl top pods -n community
kubectl describe resourcequota -n community
```

#### 数据库连接失败

```bash
# 1. 检查MySQL服务状态
kubectl get pods -n community -l app=mysql

# 2. 检查MySQL连接数
kubectl exec -it mysql-0 -n community -- mysql -e "SHOW PROCESSLIST;"

# 3. 检查连接配置
kubectl exec -it <pod-name> -n community -- env | grep MYSQL

# 4. 检查网络连通性
kubectl exec -it <pod-name> -n community -- nc -zv mysql 3306

# 5. 检查MySQL日志
kubectl logs mysql-0 -n community
```

#### 服务响应慢

```bash
# 1. 检查服务指标
curl http://<pod-ip>:8080/actuator/metrics

# 2. 检查JVM状态
curl http://<pod-ip>:8080/actuator/jvm

# 3. 检查线程堆栈
curl http://<pod-ip>:8080/actuator/threaddump

# 4. 检查数据库慢查询
kubectl exec -it mysql-0 -n community -- mysql -e "SELECT * FROM information_schema.processlist WHERE time > 5;"

# 5. 检查Redis状态
kubectl exec -it redis-0 -n community -- redis-cli info
```

### 9.3 应急预案

#### 服务降级

```yaml
# 开启熔断
# Nacos配置中心
circuitbreaker:
  enabled: true
  slidingWindowSize: 10
  failureRateThreshold: 50
  waitDurationInOpenState: 30s

# 限流配置
ratelimiter:
  enabled: true
  limitForPeriod: 100
  limitRefreshPeriod: 1s
  timeoutDuration: 5s
```

#### 扩容操作

```bash
# 快速扩容
kubectl scale deployment order-service -n community --replicas=10

# 自动扩容调整
kubectl patch hpa order-service-hpa -n community --type=json -p='[
  {"op": "replace", "path": "/spec/maxReplicas", "value": 20}
]'
```

#### 数据库切换

```bash
# 主从切换
kubectl exec -it mysql-0 -n community -- mysql -e "SET GLOBAL read_only=OFF;"
kubectl exec -it mysql-1 -n community -- mysql -e "SET GLOBAL read_only=ON;"

# 更新服务连接
kubectl set env deployment/community-api MYSQL_HOST=mysql-1 -n community
```

---

## 附录

### 附录A：常用命令

```bash
# 查看所有服务状态
kubectl get all -n community

# 查看服务日志
kubectl logs -f deployment/order-service -n community

# 进入容器
kubectl exec -it deployment/order-service -n community -- /bin/sh

# 重启服务
kubectl rollout restart deployment/order-service -n community

# 回滚服务
kubectl rollout undo deployment/order-service -n community

# 查看资源使用
kubectl top pods -n community
kubectl top nodes

# 查看事件
kubectl get events -n community --sort-by='.lastTimestamp'
```

### 附录B：文档修订记录

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0 | 2026-04-01 | 运维团队 | 初始版本 |

---

> **文档结束**
