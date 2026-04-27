# Day 50 — Deploy to Cloud (Production-Grade)

## 🎯 Mục tiêu hôm nay

- So sánh các options: Render, Fly.io, Railway, AWS ECS, GCP Cloud Run, Kubernetes
- Deploy TaskFlow lên Fly.io (đơn giản, chi phí thấp) HOẶC AWS ECS Fargate (production-grade)
- Setup managed PostgreSQL + Redis
- TLS với Let's Encrypt
- Custom domain, DNS
- Logging, monitoring, alerting (basic)
- Rollback strategy
- Cost optimization

**Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (45 min)

### Cloud platform comparison (2026)

| Platform | DX | Price | Scale | Best for |
|---|---|---|---|---|
| **Fly.io** | ⭐⭐⭐⭐⭐ | $-$$ | Medium | Side project → small startup |
| **Railway** | ⭐⭐⭐⭐⭐ | $$ | Small-Medium | MVPs, quick demos |
| **Render** | ⭐⭐⭐⭐ | $$ | Medium | Heroku replacement |
| **GCP Cloud Run** | ⭐⭐⭐⭐ | $ (scale-to-zero) | High | Serverless containers |
| **AWS ECS Fargate** | ⭐⭐⭐ | $$$ | High | Production AWS shop |
| **AWS EKS / GKE** | ⭐⭐ | $$$$ | Very High | Enterprise, multi-team |
| **Self-hosted K8s** | ⭐ | $ (DIY) | Very High | Cost control, full control |

**Khuyến nghị cho TaskFlow MVP**: **Fly.io** (dễ, rẻ, đủ dùng). Khi scale → **AWS ECS** hoặc **K8s**.

### Layered architecture

```
        ┌─────────────┐
        │   DNS (R53) │
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │  CDN (CF)   │ ← static assets, edge cache
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │ Load Balancer│
        └──────┬──────┘
       ┌───────┼───────┐
       ▼       ▼       ▼
    [API-1] [API-2] [Web-1]
       │       │
       └───┬───┘
           ▼
    ┌─────────────┐  ┌─────────────┐
    │ PostgreSQL  │  │    Redis    │
    │ (managed)   │  │ (managed)   │
    └─────────────┘  └─────────────┘
```

---

## 🧪 Path A: Deploy lên Fly.io (90 min)

### Setup

```bash
brew install flyctl                # hoặc curl -L https://fly.io/install.sh | sh
fly auth signup                    # hoặc fly auth login
```

### Create apps

```bash
cd backend
fly launch --no-deploy             # tạo fly.toml
# Chọn region: sin (Singapore - gần VN)
# Postgres: yes (tự tạo managed PG)
# Redis: yes (Upstash via fly)
```

### `backend/fly.toml`

```toml
app = "taskflow-api"
primary_region = "sin"

[build]
  dockerfile = "Dockerfile"

[env]
  SPRING_PROFILES_ACTIVE = "prod"
  JAVA_OPTS = "-XX:+UseG1GC -XX:MaxRAMPercentage=70 -XX:InitialRAMPercentage=50"

[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = "stop"        # scale to zero
  auto_start_machines = true
  min_machines_running = 1
  processes = ["app"]

  [http_service.concurrency]
    type = "requests"
    soft_limit = 100
    hard_limit = 200

  [[http_service.checks]]
    interval = "30s"
    timeout = "5s"
    grace_period = "30s"
    method = "GET"
    path = "/actuator/health"

[[services]]
  protocol = "tcp"
  internal_port = 8080

[[vm]]
  size = "shared-cpu-1x"
  memory = "1gb"

[deploy]
  release_command = "java -jar app.jar --spring.flyway.enabled=true --spring.main.web-application-type=none --exit-on-completion=true"
  strategy = "rolling"
```

### Set secrets

```bash
fly secrets set \
  JWT_SECRET=$(openssl rand -base64 64) \
  MAIL_HOST=smtp.sendgrid.net \
  MAIL_USERNAME=apikey \
  MAIL_PASSWORD=SG.xxx
```

### Deploy

```bash
fly deploy
fly status
fly logs
fly ssh console     # vào container debug
```

### Frontend

```bash
cd ../frontend
fly launch --no-deploy
# fly.toml minimal, build sẵn dist/, serve qua nginx
fly deploy
```

### Custom domain

```bash
fly certs create taskflow.app
# Fly trả về CNAME / A / AAAA records → cập nhật DNS
fly certs check taskflow.app
```

---

## 🧪 Path B: AWS ECS Fargate (90 min)

### Architecture

```
Route53 → CloudFront → ALB → ECS Fargate (api)
                          ↘  ECS Fargate (web)
                              ↓
                          RDS PostgreSQL
                          ElastiCache Redis
                          S3 (uploads)
```

### Terraform skeleton (`infra/main.tf`)

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket = "taskflow-tfstate"
    key    = "prod/terraform.tfstate"
    region = "ap-southeast-1"
    dynamodb_table = "taskflow-tflock"
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

# VPC
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = "taskflow"
  cidr    = "10.0.0.0/16"
  azs             = ["ap-southeast-1a", "ap-southeast-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = true
}

# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "taskflow"
  setting { name = "containerInsights"; value = "enabled" }
}

# ECS Service
resource "aws_ecs_service" "api" {
  name            = "api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = module.vpc.private_subnets
    security_groups  = [aws_security_group.api.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 8080
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}

# RDS
module "rds" {
  source  = "terraform-aws-modules/rds/aws"
  version = "~> 6.0"
  identifier = "taskflow-prod"
  engine     = "postgres"
  engine_version = "17.5"
  instance_class = "db.t4g.small"
  allocated_storage = 20
  max_allocated_storage = 100
  db_name  = "taskflow"
  username = "taskflow"
  manage_master_user_password = true
  multi_az = true
  backup_retention_period = 7
  deletion_protection     = true
  vpc_security_group_ids = [aws_security_group.rds.id]
  subnet_ids             = module.vpc.private_subnets
}

# ElastiCache Redis
resource "aws_elasticache_replication_group" "redis" {
  replication_group_id = "taskflow-redis"
  description          = "TaskFlow Redis"
  engine               = "redis"
  engine_version       = "7.1"
  node_type            = "cache.t4g.micro"
  num_cache_clusters   = 2
  automatic_failover_enabled = true
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
}
```

### Deploy

```bash
terraform init
terraform plan
terraform apply

# Push image
aws ecr get-login-password | docker login --username AWS --password-stdin xxx.dkr.ecr.ap-southeast-1.amazonaws.com
docker push xxx/taskflow-api:v0.1.0

# Update ECS service
aws ecs update-service --cluster taskflow --service api --force-new-deployment
```

---

## 🧪 Logging & Monitoring (45 min)

### Logs aggregation options

| Option | Cost | Retention | Search |
|---|---|---|---|
| CloudWatch Logs | $$ | configurable | basic |
| Datadog Logs | $$$ | 15 days+ | excellent |
| Grafana Loki | $ (self-host) | unlimited | good |
| BetterStack | $$ | 30 days | excellent |

### Spring Boot → JSON logs

```xml
<dependency>
  <groupId>net.logstash.logback</groupId>
  <artifactId>logstash-logback-encoder</artifactId>
  <version>7.4</version>
</dependency>
```

`logback-spring.xml`:
```xml
<configuration>
  <springProfile name="prod">
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
      <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        <customFields>{"app":"taskflow-api","env":"prod"}</customFields>
      </encoder>
    </appender>
    <root level="INFO">
      <appender-ref ref="JSON" />
    </root>
  </springProfile>
</configuration>
```

### Metrics → Prometheus → Grafana Cloud (free tier)

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Grafana Cloud nhận remote write từ Prometheus → dashboards có sẵn cho Spring Boot.

### Alerting

Critical alerts (PagerDuty / Slack):
- API error rate > 1% trong 5 phút
- p95 latency > 1s trong 5 phút
- Memory > 90% trong 10 phút
- DB connection pool exhausted

---

## 🟢 Bài tập cơ bản (60 min)

1. Deploy TaskFlow API + Web lên Fly.io. URL: `https://taskflow-api.fly.dev`, `https://taskflow.fly.dev`.
2. Test smoke: register → login → create task. Verify HTTPS.
3. `fly logs` để debug 1 issue cố ý gây ra.

## 🟡 Bài tập trung bình (90 min)

**Custom domain + email**:
- Mua domain từ Namecheap/Cloudflare ($10/year)
- Setup DNS: `app.taskflow.dev → web`, `api.taskflow.dev → api`
- TLS auto (Fly.io tự lấy Let's Encrypt)
- Setup SendGrid/Postmark API key, send transactional email từ register flow

## 🔴 Bài tập nâng cao (120 min)

**Blue-Green deployment** trên Fly.io:
- Deploy v0.1.0 → traffic 100%
- Deploy v0.2.0 (new app `taskflow-api-green`) → traffic 0%
- Manual smoke test trên green
- Switch traffic 100% (DNS update / Fly proxy config)
- Hold v0.1.0 1h, sau OK → tear down

So sánh với rolling update default → trade-offs.

**Bonus**: Setup synthetic monitoring (UptimeRobot free) ping API mỗi 5 phút từ 3 location → alert nếu down.

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt hypothesis-driven**:
> "TaskFlow API trên prod đôi lúc bị p95 latency spike từ 200ms lên 3s, không reproduce được local. List 7 hypotheses (cold start? GC pause? DB connection pool? N+1 query? lock contention? network? kernel?), với mỗi cái:
> 1. Symptom đặc trưng
> 2. Cách verify (metric / log / tool)
> 3. Mitigation
>
> Sau đó, sắp xếp theo probability dựa trên fact: 'Spike xảy ra mỗi 30 phút' và 'CPU không tăng'."

Áp dụng tư duy này khi gặp issue thật.

---

## ✅ Self-check

- [ ] App accessible qua HTTPS với custom domain
- [ ] DB / Redis dùng managed (không self-host)
- [ ] Logs centralized, có thể search 7 ngày qua
- [ ] Metrics dashboard có (latency, error rate, throughput, DB connections)
- [ ] Có alert basic (downtime, error spike)
- [ ] Rollback < 5 phút (image previous tag exist)
- [ ] Cost estimate < $50/tháng cho MVP

## 📎 References

- [Fly.io Docs](https://fly.io/docs/)
- [AWS ECS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/)
- [Twelve-Factor App](https://12factor.net/)
- [Google SRE Book](https://sre.google/books/)

## 📝 Daily journal

> 🎉 **Phase 5 hoàn thành!** App đã chạy production-grade. List 5 thứ bạn còn lo lắng về production (security holes? backup? disaster recovery? scaling? compliance?) và plan giải quyết trong 30 ngày tới.
