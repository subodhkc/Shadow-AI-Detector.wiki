Shadow AI Detector™ - Deployment Procedures
1. Executive Summary
Product Name: Shadow AI Detector™
 Deployment Procedures Version: 1.0
 Document Version: 1.0
 Date: September 12, 2025
 Author: DevOps and Platform Teams
1.1 Deployment Overview
This document outlines comprehensive deployment procedures for Shadow AI Detector™, covering infrastructure provisioning, application deployment, security configuration, and operational procedures. Our deployment strategy emphasizes automation, security, reliability, and compliance with enterprise standards.
1.2 Deployment Objectives
Zero-downtime deployments with blue-green deployment strategy
Automated rollback capabilities for rapid incident response
Security-first approach with infrastructure hardening
Compliance adherence with SOC 2 and regulatory requirements
Scalability to support enterprise customer growth
2. Infrastructure Architecture
2.1 Multi-Cloud Strategy
2.1.1 Primary Cloud Provider (AWS)
# Primary Production Environment
primary_cloud:
  provider: AWS
  region: us-east-1
  availability_zones: [us-east-1a, us-east-1b, us-east-1c]
  
  infrastructure:
    compute:
      - EKS cluster (Kubernetes 1.27)
      - EC2 instances (c5.large to c5.4xlarge)
      - Auto Scaling Groups
      - Application Load Balancers
    
    storage:
      - RDS PostgreSQL Multi-AZ
      - ElastiCache Redis Cluster
      - S3 buckets with versioning
      - EBS volumes with encryption
    
    networking:
      - VPC with private/public subnets
      - NAT Gateways
      - Internet Gateway
      - Route 53 DNS
    
    security:
      - AWS WAF
      - AWS Shield Advanced
      - AWS KMS for encryption
      - AWS Secrets Manager

2.1.2 Disaster Recovery Environment (Azure)
# DR Environment Configuration
disaster_recovery:
  provider: Azure
  region: East US 2
  
  infrastructure:
    compute:
      - AKS cluster
      - Virtual Machine Scale Sets
      - Azure Load Balancer
    
    storage:
      - Azure Database for PostgreSQL
      - Azure Cache for Redis
      - Azure Blob Storage
    
    networking:
      - Virtual Network (VNet)
      - Azure DNS
      - ExpressRoute connection

2.2 Kubernetes Cluster Configuration
2.2.1 Production Cluster Setup
# production-cluster.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shadow-ai-prod
  labels:
    environment: production
    app: shadow-ai-detector

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: shadow-ai-prod
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
        version: v1
    spec:
      serviceAccountName: shadow-ai-api
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 2000
      containers:
      - name: api
        image: shadowai/api-service:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-credentials
              key: url
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 4Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true

---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: shadow-ai-prod
spec:
  selector:
    app: api-service
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: shadow-ai-prod
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - api.shadowaidetector.com
    secretName: api-tls-cert
  rules:
  - host: api.shadowaidetector.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80

3. Deployment Pipeline
3.1 CI/CD Pipeline Architecture
graph LR
    A[Developer Push] --> B[GitHub Actions]
    B --> C[Build & Test]
    C --> D[Security Scan]
    D --> E[Build Container]
    E --> F[Push to Registry]
    F --> G[Deploy to Staging]
    G --> H[Integration Tests]
    H --> I[Security Tests]
    I --> J[Performance Tests]
    J --> K[Approval Gate]
    K --> L[Deploy to Production]
    L --> M[Health Checks]
    M --> N[Monitoring]

3.2 GitHub Actions Deployment Workflow
3.2.1 Production Deployment Pipeline
# .github/workflows/deploy-production.yml
name: Production Deployment

on:
  push:
    tags:
      - 'v*'

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: shadowai/detector

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  build:
    needs: security-scan
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Log in to Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=tag
            type=sha,prefix={{branch}}-
      
      - name: Build and push Docker image
        id: build
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --region us-east-1 --name shadow-ai-staging
      
      - name: Deploy to staging
        run: |
          envsubst < k8s/staging/deployment.yaml | kubectl apply -f -
          kubectl rollout status deployment/api-service -n shadow-ai-staging --timeout=600s
        env:
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
          IMAGE_DIGEST: ${{ needs.build.outputs.image-digest }}

  integration-tests:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run integration tests
        run: npm run test:integration
        env:
          TEST_API_URL: https://staging-api.shadowaidetector.com
          TEST_API_KEY: ${{ secrets.STAGING_API_KEY }}

  deploy-production:
    needs: [build, integration-tests]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.PROD_AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.PROD_AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --region us-east-1 --name shadow-ai-production
      
      - name: Blue-Green Deployment
        run: |
          ./scripts/blue-green-deploy.sh
        env:
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
          NAMESPACE: shadow-ai-prod
          SERVICE_NAME: api-service
      
      - name: Post-deployment verification
        run: |
          ./scripts/post-deploy-checks.sh
        env:
          API_URL: https://api.shadowaidetector.com
          HEALTH_CHECK_TIMEOUT: 300

  notify:
    needs: [deploy-production]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          channel: '#deployments'
          webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
          fields: repo,message,commit,author,action,eventName,ref,workflow

3.3 Blue-Green Deployment Script
3.3.1 Blue-Green Deployment Implementation
#!/bin/bash
# scripts/blue-green-deploy.sh

set -euo pipefail

# Configuration
NAMESPACE=${NAMESPACE:-shadow-ai-prod}
SERVICE_NAME=${SERVICE_NAME:-api-service}
IMAGE_TAG=${IMAGE_TAG}
HEALTH_CHECK_TIMEOUT=${HEALTH_CHECK_TIMEOUT:-300}

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

log() {
    echo -e "${GREEN}[$(date +'%Y-%m-%d %H:%M:%S')] $1${NC}"
}

error() {
    echo -e "${RED}[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1${NC}" >&2
}

warn() {
    echo -e "${YELLOW}[$(date +'%Y-%m-%d %H:%M:%S')] WARNING: $1${NC}"
}

# Determine current and target environments
current_env=$(kubectl get service $SERVICE_NAME -n $NAMESPACE -o jsonpath='{.spec.selector.version}' || echo "blue")
if [ "$current_env" = "blue" ]; then
    target_env="green"
else
    target_env="blue"
fi

log "Current environment: $current_env"
log "Target environment: $target_env"
log "Deploying image: $IMAGE_TAG"

# Deploy to target environment
log "Deploying to $target_env environment..."

# Update deployment manifest with new image and environment
envsubst << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${SERVICE_NAME}-${target_env}
  namespace: ${NAMESPACE}
  labels:
    app: ${SERVICE_NAME}
    version: ${target_env}
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
  selector:
    matchLabels:
      app: ${SERVICE_NAME}
      version: ${target_env}
  template:
    metadata:
      labels:
        app: ${SERVICE_NAME}
        version: ${target_env}
    spec:
      containers:
      - name: api
        image: ${IMAGE_TAG}
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: "production"
        - name: DEPLOYMENT_ENVIRONMENT
          value: "${target_env}"
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 4Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
EOF

# Wait for deployment to be ready
log "Waiting for $target_env deployment to be ready..."
kubectl rollout status deployment/${SERVICE_NAME}-${target_env} -n $NAMESPACE --timeout=${HEALTH_CHECK_TIMEOUT}s

# Verify health of new deployment
log "Performing health checks on $target_env environment..."
kubectl run health-check-${target_env} --rm -i --restart=Never --image=curlimages/curl -- \
  curl -f http://${SERVICE_NAME}-${target_env}.${NAMESPACE}.svc.cluster.local/health

if [ $? -ne 0 ]; then
    error "Health check failed for $target_env environment"
    exit 1
fi

# Run smoke tests
log "Running smoke tests against $target_env environment..."
./scripts/smoke-tests.sh http://${SERVICE_NAME}-${target_env}.${NAMESPACE}.svc.cluster.local

if [ $? -ne 0 ]; then
    error "Smoke tests failed for $target_env environment"
    exit 1
fi

# Switch traffic to new environment
log "Switching traffic to $target_env environment..."
kubectl patch service $SERVICE_NAME -n $NAMESPACE -p '{"spec":{"selector":{"version":"'$target_env'"}}}'

# Wait for traffic to stabilize
log "Waiting for traffic to stabilize..."
sleep 30

# Verify production health
log "Verifying production health after traffic switch..."
for i in {1..10}; do
    if curl -f https://api.shadowaidetector.com/health; then
        log "Production health check $i/10 passed"
        break
    else
        error "Production health check $i/10 failed"
        if [ $i -eq 10 ]; then
            error "All production health checks failed, rolling back..."
            kubectl patch service $SERVICE_NAME -n $NAMESPACE -p '{"spec":{"selector":{"version":"'$current_env'"}}}'
            exit 1
        fi
        sleep 10
    fi
done

# Scale down old environment
log "Scaling down $current_env environment..."
kubectl scale deployment ${SERVICE_NAME}-${current_env} -n $NAMESPACE --replicas=1

log "Blue-green deployment completed successfully!"
log "Active environment: $target_env"
log "Standby environment: $current_env (scaled to 1 replica)"

4. Environment Configuration
4.1 Environment-Specific Configurations
4.1.1 Development Environment
# environments/development.yaml
environment: development
domain: dev.shadowaidetector.com

database:
  host: localhost
  port: 5432
  database: shadow_ai_dev
  ssl: false
  pool_size: 5

redis:
  host: localhost
  port: 6379
  cluster: false

logging:
  level: debug
  format: json
  outputs: [console]

security:
  cors_origins: ["http://localhost:3000", "http://localhost:8080"]
  csrf_enabled: false
  rate_limiting:
    enabled: true
    requests_per_minute: 1000

integrations:
  microsoft365:
    client_id: dev-client-id
    tenant_id: dev-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read"]
  
  slack:
    client_id: dev-slack-client-id
    scopes: ["channels:read", "chat:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 1.0

4.1.2 Staging Environment
# environments/staging.yaml
environment: staging
domain: staging.shadowaidetector.com

database:
  host: staging-db.cluster-xyz.us-east-1.rds.amazonaws.com
  port: 5432
  database: shadow_ai_staging
  ssl: true
  ssl_mode: require
  pool_size: 10

redis:
  host: staging-redis.xyz.cache.amazonaws.com
  port: 6379
  cluster: true
  ssl: true

logging:
  level: info
  format: json
  outputs: [console, cloudwatch]

security:
  cors_origins: ["https://staging-app.shadowaidetector.com"]
  csrf_enabled: true
  rate_limiting:
    enabled: true
    requests_per_minute: 500

integrations:
  microsoft365:
    client_id: staging-client-id
    tenant_id: staging-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read", "https://graph.microsoft.com/User.Read"]
  
  slack:
    client_id: staging-slack-client-id
    scopes: ["channels:read", "chat:read", "files:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 0.1
  
compliance:
  data_retention_days: 30
  audit_logging: enabled
  encryption_at_rest: enabled

4.1.3 Production Environment
# environments/production.yaml
environment: production
domain: shadowaidetector.com

database:
  host: prod-db.cluster-abc.us-east-1.rds.amazonaws.com
  port: 5432
  database: shadow_ai_production
  ssl: true
  ssl_mode: require
  pool_size: 20
  backup_retention: 30
  multi_az: true

redis:
  host: prod-redis.abc.cache.amazonaws.com
  port: 6379
  cluster: true
  ssl: true
  backup_enabled: true

logging:
  level: warn
  format: json
  outputs: [console, cloudwatch, datadog]

security:
  cors_origins: ["https://app.shadowaidetector.com"]
  csrf_enabled: true
  rate_limiting:
    enabled: true
    requests_per_minute: 100
  waf_enabled: true
  ddos_protection: true

integrations:
  microsoft365:
    client_id: prod-client-id
    tenant_id: prod-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read", "https://graph.microsoft.com/User.Read"]
  
  slack:
    client_id: prod-slack-client-id
    scopes: ["channels:read", "chat:read", "files:read", "users:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 0.01
  alerting_enabled: true
  
compliance:
  data_retention_days: 2555  # 7 years
  audit_logging: enabled
  encryption_at_rest: enabled
  soc2_controls: enabled
  gdpr_compliance: enabled
  backup_encryption: enabled

4.2 Secrets Management
4.2.1 AWS Secrets Manager Configuration
#!/bin/bash
# scripts/setup-secrets.sh

# Database credentials
aws secretsmanager create-secret \
  --name "shadow-ai/production/database" \
  --description "Production database credentials" \
  --secret-string '{
    "username": "shadow_ai_prod",
    "password": "'"$(openssl rand -base64 32)"'",
    "host": "prod-db.cluster-abc.us-east-1.rds.amazonaws.com",
    "port": "5432",
    "database": "shadow_ai_production"
  }'

# Redis credentials
aws secretsmanager create-secret \
  --name "shadow-ai/production/redis" \
  --description "Production Redis credentials" \
  --secret-string '{
    "host": "prod-redis.abc.cache.amazonaws.com",
    "port": "6379",
    "auth_token": "'"$(openssl rand -base64 32)"'"
  }'

# JWT signing key
aws secretsmanager create-secret \
  --name "shadow-ai/production/jwt-key" \
  --description "JWT signing key" \
  --secret-string '{
    "key": "'"$(openssl rand -base64 64)"'"
  }'

# Microsoft 365 integration
aws secretsmanager create-secret \
  --name "shadow-ai/production/microsoft365" \
  --description "Microsoft 365 integration credentials" \
  --secret-string '{
    "client_id": "12345678-1234-1234-1234-123456789012",
    "client_secret": "client-secret-here",
    "tenant_id": "87654321-4321-4321-4321-210987654321"
  }'

# Slack integration
aws secretsmanager create-secret \
  --name "shadow-ai/production/slack" \
  --description "Slack integration credentials" \
  --secret-string '{
    "client_id": "1234567890.1234567890",
    "client_secret": "slack-client-secret-here",
    "signing_secret": "slack-signing-secret-here"
  }'

4.2.2 Kubernetes Secret Integration
# k8s/secrets/external-secrets.yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-manager
  namespace: shadow-ai-prod
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        secretRef:
          accessKeyID:
            name: awssm-secret
            key: access-key
          secretAccessKey:
            name: awssm-secret
            key: secret-access-key

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: shadow-ai-prod
spec:
  refreshInterval: 15s
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: database-credentials
    creationPolicy: Owner
  data:
  - secretKey: url
    remoteRef:
      key: shadow-ai/production/database
      property: url
  - secretKey: username
    remoteRef:
      key: shadow-ai/production/database
      property: username
  - secretKey: password
    remoteRef:
      key: shadow-ai/production/database
      property: password

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: integration-secrets
  namespace: shadow-ai-prod
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: integration-secrets
    creationPolicy: Owner
  data:
  - secretKey: microsoft365-client-id
    remoteRef:
      key: shadow-ai/production/microsoft365
      property: client_id
  - secretKey: microsoft365-client-secret
    remoteRef:
      key: shadow-ai/production/microsoft365
      property: client_secret
  - secretKey: slack-client-id
    remoteRef:
      key: shadow-ai/production/slack
      property: client_id
  - secretKey: slack-client-secret
    remoteRef:
      key: shadow-ai/production/slack
      property: client_secret

5. Database Migration and Management
5.1 Database Migration Strategy
5.1.1 Migration Pipeline
// migrations/20250912_001_initial_schema.js
exports.up = async function(knex) {
  // Create tenants table
  await knex.schema.createTable('tenants', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.string('name', 255).notNullable();
    table.string('domain', 255).unique().notNullable();
    table.jsonb('settings').defaultTo('{}');
    table.timestamps(true, true);
    
    table.index(['domain']);
  });
  
  // Create users table
  await knex.schema.createTable('users', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.string('email', 255).notNullable();
    table.string('password_hash', 255);
    table.string('first_name', 100);
    table.string('last_name', 100);
    table.string('role', 50).notNullable();
    table.jsonb('permissions').defaultTo('[]');
    table.timestamp('last_login');
    table.boolean('active').defaultTo(true);
    table.timestamps(true, true);
    
    table.unique(['tenant_id', 'email']);
    table.index(['tenant_id', 'role']);
    table.index(['email']);
  });
  
  // Create incidents table
  await knex.schema.createTable('incidents', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.string('user_id', 255);
    table.string('platform', 50).notNullable();
    table.integer('risk_score').notNullable();
    table.string('severity', 20).notNullable();
    table.boolean('has_ai_usage').defaultTo(false);
    table.string('ai_service', 50);
    table.jsonb('evidence').defaultTo('{}');
    table.text('content_hash');
    table.string('status', 20).defaultTo('open');
    table.uuid('resolved_by');
    table.timestamp('resolved_at');
    table.timestamps(true, true);
    
    table.index(['tenant_id', 'created_at']);
    table.index(['tenant_id', 'risk_score']);
    table.index(['tenant_id', 'platform']);
    table.index(['tenant_id', 'status']);
    table.index(['has_ai_usage', 'ai_service']);
  });
  
  // Create audit_logs table
  await knex.schema.createTable('audit_logs', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.uuid('user_id');
    table.string('action', 100).notNullable();
    table.string('resource_type', 50);
    table.uuid('resource_id');
    table.jsonb('details');
    table.inet('ip_address');
    table.text('user_agent');
    table.timestamp('created_at').defaultTo(knex.fn.now());
    
    table.index(['tenant_id', 'created_at']);
    table.index(['user_id', 'action']);
    table.index(['resource_type', 'resource_id']);
  });
};

exports.down = async function(knex) {
  await knex.schema.dropTableIfExists('audit_logs');
  await knex.schema.dropTableIfExists('incidents');
  await knex.schema.dropTableIfExists('users');
  await knex.schema.dropTableIfExists('tenants');
};

5.1.2 Migration Deployment Script
#!/bin/bash
# scripts/migrate-database.sh

set -euo pipefail

ENVIRONMENT=${1:-staging}
DRY_RUN=${2:-false}

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

error() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1" >&2
    exit 1
}

# Load environment configuration
case $ENVIRONMENT in
    "staging")
        DB_HOST="staging-db.cluster-xyz.us-east-1.rds.amazonaws.com"
        DB_NAME="shadow_ai_staging"
        ;;
    "production")
        DB_HOST="prod-db.cluster-abc.us-east-1.rds.amazonaws.com"
        DB_NAME="shadow_ai_production"
        ;;
    *)
        error "Invalid environment: $ENVIRONMENT"
        ;;
esac

# Get database credentials from AWS Secrets Manager
log "Retrieving database credentials from AWS Secrets Manager..."
DB_CREDENTIALS=$(aws secretsmanager get-secret-value \
    --secret-id "shadow-ai/${ENVIRONMENT}/database" \
    --query SecretString --output text)

DB_USER=$(echo $DB_

DB_USER=$(echo $DB_CREDENTIALS | jq -r '.username') DB_PASSWORD=$(echo $DB_CREDENTIALS | jq -r '.password')
Construct database URL
DATABASE_URL="postgresql://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:5432/${DB_NAME}"
Create backup before migration
log "Creating database backup before migration..." BACKUP_FILE="backup_${ENVIRONMENT}$(date +%Y%m%d%H%M%S).sql" pg_dump "$DATABASE_URL" > "$BACKUP_FILE"
if [ $? -eq 0 ]; then log "Database backup created: $BACKUP_FILE" # Upload backup to S3 aws s3 cp "$BACKUP_FILE" "s3://shadow-ai-backups/${ENVIRONMENT}/" rm "$BACKUP_FILE" else error "Failed to create database backup" fi
Check migration status
log "Checking current migration status..." npm run knex migrate:status --env=$ENVIRONMENT
if [ "$DRY_RUN" = "true" ]; then log "DRY RUN: Would run migrations for $ENVIRONMENT environment" npm run knex migrate:list --env=$ENVIRONMENT exit 0 fi
Run migrations
log "Running database migrations for $ENVIRONMENT environment..." npm run knex migrate:latest --env=$ENVIRONMENT
if [ $? -eq 0 ]; then log "Database migrations completed successfully" else error "Database migration failed" fi
Verify migration
log "Verifying migration status..." npm run knex migrate:status --env=$ENVIRONMENT
log "Database migration process completed for $ENVIRONMENT"

### 5.2 Database Backup and Recovery

#### 5.2.1 Automated Backup Strategy
```bash
#!/bin/bash
# scripts/backup-database.sh

set -euo pipefail

ENVIRONMENT=${1:-production}
BACKUP_TYPE=${2:-full}  # full, incremental, or point-in-time

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

# Configuration based on environment
case $ENVIRONMENT in
    "production")
        DB_IDENTIFIER="prod-db-cluster"
        S3_BUCKET="shadow-ai-backups-prod"
        RETENTION_DAYS=30
        ;;
    "staging")
        DB_IDENTIFIER="staging-db-cluster"
        S3_BUCKET="shadow-ai-backups-staging"
        RETENTION_DAYS=7
        ;;
esac

case $BACKUP_TYPE in
    "full")
        log "Creating full database backup..."
        
        # Create RDS snapshot
        SNAPSHOT_ID="${DB_IDENTIFIER}-full-$(date +%Y%m%d-%H%M%S)"
        aws rds create-db-cluster-snapshot \
            --db-cluster-identifier $DB_IDENTIFIER \
            --db-cluster-snapshot-identifier $SNAPSHOT_ID
        
        log "RDS snapshot created: $SNAPSHOT_ID"
        
        # Wait for snapshot completion
        aws rds wait db-cluster-snapshot-completed \
            --db-cluster-snapshot-identifier $SNAPSHOT_ID
        
        # Export snapshot to S3
        aws rds start-export-task \
            --export-task-identifier "${SNAPSHOT_ID}-export" \
            --source-arn "arn:aws:rds:us-east-1:$(aws sts get-caller-identity --query Account --output text):cluster-snapshot:$SNAPSHOT_ID" \
            --s3-bucket-name $S3_BUCKET \
            --s3-prefix "full-backups/$(date +%Y/%m/%d)/" \
            --iam-role-arn "arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/rds-s3-export-role"
        ;;
        
    "incremental")
        log "Creating incremental backup using WAL-E..."
        
        # Use WAL-E for incremental backups
        envdir /etc/wal-e.d/env wal-e backup-push /var/lib/postgresql/data
        ;;
        
    "point-in-time")
        log "Point-in-time backup information:"
        
        # Display current backup retention window
        aws rds describe-db-clusters \
            --db-cluster-identifier $DB_IDENTIFIER \
            --query 'DBClusters[0].BackupRetentionPeriod'
        ;;
esac

# Cleanup old backups
log "Cleaning up backups older than $RETENTION_DAYS days..."
aws s3 ls s3://$S3_BUCKET/ --recursive | \
    awk '$1 < "'$(date -d "$RETENTION_DAYS days ago" '+%Y-%m-%d')'" {print $4}' | \
    xargs -I {} aws s3 rm s3://$S3_BUCKET/{}

log "Backup process completed for $ENVIRONMENT ($BACKUP_TYPE)"

5.2.2 Database Recovery Procedures
#!/bin/bash
# scripts/restore-database.sh

set -euo pipefail

ENVIRONMENT=${1}
BACKUP_SOURCE=${2}  # snapshot-id, s3-location, or point-in-time
RESTORE_TARGET=${3:-new-cluster}

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

error() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1" >&2
    exit 1
}

# Validate environment
case $ENVIRONMENT in
    "staging"|"production"|"disaster-recovery")
        log "Initiating database restore for $ENVIRONMENT environment"
        ;;
    *)
        error "Invalid environment: $ENVIRONMENT"
        ;;
esac

# Stop application traffic
log "Stopping application traffic to prevent data inconsistency..."
kubectl scale deployment api-service --replicas=0 -n shadow-ai-$ENVIRONMENT

case $BACKUP_SOURCE in
    snapshot-*)
        log "Restoring from RDS snapshot: $BACKUP_SOURCE"
        
        # Restore from snapshot
        NEW_CLUSTER_ID="${ENVIRONMENT}-restored-$(date +%Y%m%d-%H%M%S)"
        aws rds restore-db-cluster-from-snapshot \
            --db-cluster-identifier $NEW_CLUSTER_ID \
            --snapshot-identifier $BACKUP_SOURCE \
            --engine aurora-postgresql
        
        # Wait for cluster to be available
        log "Waiting for restored cluster to be available..."
        aws rds wait db-cluster-available --db-cluster-identifier $NEW_CLUSTER_ID
        ;;
        
    s3://*)
        log "Restoring from S3 backup: $BACKUP_SOURCE"
        
        # Create new cluster and restore from S3
        # Implementation depends on backup format
        ;;
        
    point-in-time)
        RESTORE_TIME=${4:-$(date -u -d '1 hour ago' '+%Y-%m-%dT%H:%M:%S.000Z')}
        log "Performing point-in-time restore to: $RESTORE_TIME"
        
        SOURCE_CLUSTER_ID="${ENVIRONMENT}-db-cluster"
        NEW_CLUSTER_ID="${ENVIRONMENT}-pitr-$(date +%Y%m%d-%H%M%S)"
        
        aws rds restore-db-cluster-to-point-in-time \
            --db-cluster-identifier $NEW_CLUSTER_ID \
            --source-db-cluster-identifier $SOURCE_CLUSTER_ID \
            --restore-to-time $RESTORE_TIME
        ;;
esac

# Verify data integrity
log "Verifying data integrity..."
# Run data validation queries
# Check row counts, key constraints, etc.

# Update application configuration if necessary
if [ "$RESTORE_TARGET" = "replace-primary" ]; then
    log "Updating application configuration to use restored database..."
    # Update secrets manager with new database endpoint
    # Update Kubernetes secrets
fi

# Restart application
log "Restarting application services..."
kubectl scale deployment api-service --replicas=6 -n shadow-ai-$ENVIRONMENT

log "Database restore completed successfully"

6. Security Hardening
6.1 Infrastructure Security
6.1.1 Network Security Configuration
# k8s/security/network-policies.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-service-network-policy
  namespace: shadow-ai-prod
spec:
  podSelector:
    matchLabels:
      app: api-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: nginx-ingress
    ports:
    - protocol: TCP
      port: 8080
  - from:
    - podSelector:
        matchLabels:
          app: monitoring
    ports:
    - protocol: TCP
      port: 9090  # metrics endpoint
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to:
    - podSelector:
        matchLabels:
          app: redis
    ports:
    - protocol: TCP
      port: 6379
  - to: []  # Allow external API calls
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 80

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-network-policy
  namespace: shadow-ai-prod
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: api-service
    - podSelector:
        matchLabels:
          app: migration-job
    ports:
    - protocol: TCP
      port: 5432

6.1.2 Pod Security Standards
# k8s/security/pod-security-policy.yaml
apiVersion: v1
kind: SecurityContext
metadata:
  name: restricted-security-context
spec:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 3000
  fsGroup: 2000
  seccompProfile:
    type: RuntimeDefault
  capabilities:
    drop:
    - ALL
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true

---
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: shadow-ai-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'

6.2 Application Security
6.2.1 Security Headers Configuration
// src/middleware/security.js
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');

const securityMiddleware = (app) => {
  // Security headers
  app.use(helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'", "'unsafe-inline'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        imgSrc: ["'self'", "data:", "https:"],
        connectSrc: ["'self'", "https://api.shadowaidetector.com"],
        fontSrc: ["'self'"],
        objectSrc: ["'none'"],
        mediaSrc: ["'self'"],
        frameSrc: ["'none'"],
      },
    },
    crossOriginEmbedderPolicy: { policy: "require-corp" },
    crossOriginOpenerPolicy: { policy: "same-origin" },
    crossOriginResourcePolicy: { policy: "cross-origin" },
    dnsPrefetchControl: { allow: false },
    frameguard: { action: 'deny' },
    hidePoweredBy: true,
    hsts: {
      maxAge: 31536000,
      includeSubDomains: true,
      preload: true
    },
    ieNoOpen: true,
    noSniff: true,
    originAgentCluster: true,
    permittedCrossDomainPolicies: { permittedPolicies: "none" },
    referrerPolicy: { policy: "no-referrer" },
    xssFilter: true,
  }));

  // Rate limiting
  const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: process.env.NODE_ENV === 'production' ? 100 : 1000,
    message: {
      error: 'Too many requests from this IP, please try again later.',
      retryAfter: 15 * 60
    },
    standardHeaders: true,
    legacyHeaders: false,
    handler: (req, res) => {
      res.status(429).json({
        error: 'Rate limit exceeded',
        retryAfter: Math.round(req.rateLimit.resetTime / 1000)
      });
    }
  });

  app.use('/api/', limiter);

  // CSRF protection
  const csrf = require('csurf');
  app.use(csrf({
    cookie: {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict'
    }
  }));

  // Input validation and sanitization
  app.use(require('./validation'));
};

module.exports = securityMiddleware;

6.2.2 Input Validation Middleware
// src/middleware/validation.js
const { body, param, query, validationResult } = require('express-validator');
const DOMPurify = require('isomorphic-dompurify');
const { escape } = require('html-escaper');

const handleValidationErrors = (req, res, next) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({
      error: 'Validation failed',
      details: errors.array()
    });
  }
  next();
};

const sanitizeInput = (req, res, next) => {
  // Sanitize string inputs
  const sanitizeValue = (value) => {
    if (typeof value === 'string') {
      return DOMPurify.sanitize(escape(value));
    }
    if (typeof value === 'object' && value !== null) {
      const sanitized = {};
      for (const [key, val] of Object.entries(value)) {
        sanitized[key] = sanitizeValue(val);
      }
      return sanitized;
    }
    return value;
  };

  req.body = sanitizeValue(req.body);
  req.query = sanitizeValue(req.query);
  req.params = sanitizeValue(req.params);
  
  next();
};

// Validation rules for different endpoints
const validationRules = {
  createIncident: [
    body('platform').isIn(['email', 'slack', 'github', 'jira']),
    body('content').isLength({ min: 1, max: 10000 }),
    body('riskScore').isInt({ min: 0, max: 100 }),
    body('userId').isUUID().optional(),
    handleValidationErrors
  ],
  
  updateUser: [
    param('id').isUUID(),
    body('email').isEmail().optional(),
    body('role').isIn(['Viewer', 'Security Analyst', 'CISO', 'Super Admin']).optional(),
    body('firstName').isLength({ min: 1, max: 100 }).optional(),
    body('lastName').isLength({ min: 1, max: 100 }).optional(),
    handleValidationErrors
  ],
  
  searchIncidents: [
    query('page').isInt({ min: 1 }).optional(),
    query('limit').isInt({ min: 1, max: 100 }).optional(),
    query('riskScore').isInt({ min: 0, max: 100 }).optional(),
    query('platform').isIn(['email', 'slack', 'github', 'jira']).optional(),
    query('timeRange').isIn(['1h', '24h', '7d', '30d', '90d']).optional(),
    handleValidationErrors
  ]
};

module.exports = {
  sanitizeInput,
  validationRules,
  handleValidationErrors
};

7. Monitoring and Observability
7.1 Application Monitoring
7.1.1 Prometheus Configuration
# monitoring/prometheus.yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "shadow_ai_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'kubernetes-apiservers'
    kubernetes_sd_configs:
    - role: endpoints
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    relabel_configs:
    - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
      action: keep
      regex: default;kubernetes;https

  - job_name: 'shadow-ai-api'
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

  - job_name: 'shadow-ai-detection-engine'
    static_configs:
    - targets: ['detection-service:9090']
    metrics_path: /metrics
    scrape_interval: 30s

  - job_name: 'postgresql-exporter'
    static_configs:
    - targets: ['postgres-exporter:9187']

  - job_name: 'redis-exporter'
    static_configs:
    - targets: ['redis-exporter:9121']

7.1.2 Custom Metrics Implementation
// src/monitoring/metrics.js
const prometheus = require('prom-client');

// Create a Registry to register the metrics
const register = new prometheus.Register();

// Default metrics
prometheus.collectDefaultMetrics({ register });

// Custom application metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 7, 10]
});

const aiDetectionCounter = new prometheus.Counter({
  name: 'ai_detection_total',
  help: 'Total number of AI detection attempts',
  labelNames: ['platform', 'ai_service', 'result']
});

const aiDetectionDuration = new prometheus.Histogram({
  name: 'ai_detection_duration_seconds',
  help: 'Duration of AI detection processing',
  labelNames: ['platform'],
  buckets: [0.1, 0.5, 1, 2, 5, 10, 30]
});

const activeIncidents = new prometheus.Gauge({
  name: 'active_incidents_total',
  help: 'Total number of active incidents',
  labelNames: ['tenant_id', 'severity']
});

const databaseConnections = new prometheus.Gauge({
  name: 'database_connections_active',
  help: 'Number of active database connections'
});

const integrationStatus = new prometheus.Gauge({
  name: 'integration_status',
  help: 'Status of external integrations (1=healthy, 0=unhealthy)',
  labelNames: ['integration', 'tenant_id']
});

// Register all metrics
register.registerMetric(httpRequestDuration);
register.registerMetric(aiDetectionCounter);
register.registerMetric(aiDetectionDuration);
register.registerMetric(activeIncidents);
register.registerMetric(databaseConnections);
register.registerMetric(integrationStatus);

// Middleware to track HTTP metrics
const trackHttpMetrics = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .observe(duration);
  });
  
  next();
};

// Function to track AI detection metrics
const trackAIDetection = (platform, aiService, result, duration) => {
  aiDetectionCounter.labels(platform, aiService, result).inc();
  aiDetectionDuration.labels(platform).observe(duration);
};

// Function to update active incidents
const updateActiveIncidents = async () => {
  try {
    const incidents = await db('incidents')
      .select('tenant_id', 'severity')
      .where('status', 'open')
      .groupBy('tenant_id', 'severity')
      .count('* as count');
    
    // Reset gauge
    activeIncidents.reset();
    
    // Set current values
    incidents.forEach(incident => {
      activeIncidents
        .labels(incident.tenant_id, incident.severity)
        .set(parseInt(incident.count));
    });
  } catch (error) {
    console.error('Error updating active incidents metric:', error);
  }
};

// Update metrics periodically
setInterval(updateActiveIncidents, 60000); // Every minute

module.exports = {
  register,
  trackHttpMetrics,
  trackAIDetection,
  metrics: {
    httpRequestDuration,
    aiDetectionCounter,
    aiDetectionDuration,
    activeIncidents,
    databaseConnections,
    integrationStatus
  }
};

7.2 Alerting Configuration
7.2.1 Alerting Rules
# monitoring/alert-rules.yml
groups:
- name: shadow-ai-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value }} requests per second"

  - alert: DatabaseConnectionFailure
    expr: up{job="postgresql-exporter"} == 0
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "Database connection failure"
      description: "PostgreSQL database is not reachable"

  - alert: HighCPUUsage
    expr: avg(rate(cpu_usage_seconds_total[5m])) by (instance) > 0.8
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "CPU usage is above 80% for {{ $labels.instance }}"

  - alert: LowDiskSpace
    expr: disk_free_bytes / disk_total_bytes < 0.1
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Low disk space"
      description: "Disk space is below 10% on {{ $labels.instance }}"

  - alert: SlowAIDetection
    expr: histogram_quantile(0.95, ai_detection_duration_seconds_bucket) > 30
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "AI detection is slow"
      description: "95th percentile detection time is {{ $value }} seconds"

  - alert: IntegrationDown
    expr: integration_status == 0
    for: 3m
    labels:
      severity: critical
    annotations:
      summary: "Integration is down"
      description: "{{ $labels.integration }} integration is not responding for tenant {{ $labels.tenant_id }}"

  - alert: CriticalIncidentSpike
    expr: increase(ai_detection_total{result="critical"}[10m]) > 10
    for: 0s
    labels:
      severity: critical
    annotations:
      summary: "Critical incident spike detected"
      description: "{{ $value }} critical incidents detected in the last 10 minutes"

7.2.2 Alertmanager Configuration
# monitoring/alertmanager.yml
global:
  smtp_smarthost: 'smtp.company.com:587'
  smtp_from: 'alerts@shadowaidetector.com'
  smtp_auth_username: 'alerts@shadowaidetector.com'
  smtp_auth_password: 'smtp_password'

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'default'
  routes:
  - match:
      severity: critical
    receiver: 'critical-alerts'
    group_wait: 0s
    repeat_interval: 5m
  - match:
      severity: warning
    receiver: 'warning-alerts'

receivers:
- name: 'default'
  slack_configs:
  - api_url: 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX'
    channel: '#alerts'
    title: 'Shadow AI Detector Alert'
    text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'

- name: 'critical-alerts'
  email_configs:
  - to: 'ciso@company.com,oncall@company.com'
    subject: 'CRITICAL: Shadow AI Detector Alert'
    body: |
      Alert: {{ .GroupLabels.alertname }}
      Severity: {{ .CommonLabels.severity }}
      
      {{ range .Alerts }}
      Description: {{ .Annotations.description }}
      Instance: {{ .Labels.instance }}
      Time: {{ .StartsAt }}
      {{ end }}
  slack_configs:
  - api_url: 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX'
    channel: '#critical-alerts'
    title: 'CRITICAL: Shadow AI Detector Alert'
    text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
    color: 'danger'
  pagerduty_configs:
  - routing_key: 'your-pagerduty-integration-key'
    description: '{{ .GroupLabels.alertname }}: {{ .CommonAnnotations.summary }}'

- name: 'warning-alerts'
  slack_configs:
  - api_url: 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX'
    channel: '#warnings'
    title: 'Warning: Shadow AI Detector Alert'
    text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
    color: 'warning'

inhibit_rules:
- source_match:
    severity: 'critical'
  target_match:
    severity: 'warning'
  equal: ['alertname', 'cluster', 'service']

8. Disaster Recovery Procedures
8.1 Disaster Recovery Strategy
8.1.1 Recovery Objectives
disaster_recovery_objectives:
  rto: 4_hours  # Recovery Time Objective
  rpo: 1_hour   # Recovery Point Objective
  
  tier_1_services:  # Critical services
    - api_service
    - detection_engine
    - database
    rto: 1_hour
    rpo: 15_minutes
    
  tier_2_services:  # Important services
    - web_application
    - reporting_service
    - integration_services
    rto: 4_hours
    rpo: 1_hour
    
  tier_3_services:  # Non-critical services
    - analytics_service
    - batch_processing
    rto: 8_hours
    rpo: 4_hours

8.1.2 DR Failover Script
#!/bin/bash
# scripts/disaster-recovery-failover.sh

set -euo pipefail

DR_REGION=${1:-us-west-2}
DISASTER_TYPE=${2:-full}  # full, partial, or database-only
DRY_RUN=${3:-false}

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

error() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1" >&2
    exit 1
}

# Disaster Recovery Checklist
log "=== DISASTER RECOVERY FAILOVER INITIATED ==="
log "DR Region: $DR_REGION"
log "Disaster Type: $DISASTER_TYPE"
log "Dry Run: $DRY_RUN"

if [ "$DRY_RUN" = "false" ]; then
    # Confirm disaster recovery initiation
    echo "WARNING: This will initiate disaster recovery procedures."
    echo "This action will:"
    echo "1. Stop production services in primary region"
    echo "2. Activate DR environment in $DR_REGION"
    echo "3. Update DNS to point to DR environment"
    echo "4. Notify stakeholders"
    echo ""
    read -p "Are you sure you want to proceed? (yes/no): " confirm
    
    if [ "$confirm" != "yes" ]; then
        log "Disaster recovery cancelled by user"
        exit 0
    fi
fi

# Step 1: Assess primary region status
log "Step 1: Assessing primary region status..."
PRIMARY_STATUS=$(aws ec2 describe-regions --region us-east-1 --query 'Regions[0].State' --output text 2>/dev/null || echo "unavailable")
log "Primary region status: $PRIMARY_STATUS"

# Step 2: Activate DR database
if [ "$DISASTER_TYPE" = "full" ] || [ "$DISASTER_TYPE" = "database-only" ]; then
    log "Step 2: Activating DR database..."
    
    if [ "$DRY_RUN" = "false" ]; then
        # Promote read replica to primary
        aws rds promote-read-replica \
            --db-instance-identifier shadow-ai-dr-database \
            --region $DR_REGION
        
        # Wait for promotion to complete
        aws rds wait db-instance-available \
            --db-instance-identifier shadow-ai-dr-database \
            --region $DR_REGION
        
        log# Shadow AI Detector™ - Deployment Procedures

## 1. Executive Summary

**Product Name:** Shadow AI Detector™  
**Deployment Procedures Version:** 1.0  
**Document Version:** 1.0  
**Date:** September 12, 2025  
**Author:** DevOps and Platform Teams  

### 1.1 Deployment Overview
This document outlines comprehensive deployment procedures for Shadow AI Detector™, covering infrastructure provisioning, application deployment, security configuration, and operational procedures. Our deployment strategy emphasizes automation, security, reliability, and compliance with enterprise standards.

### 1.2 Deployment Objectives
- **Zero-downtime deployments** with blue-green deployment strategy
- **Automated rollback** capabilities for rapid incident response
- **Security-first** approach with infrastructure hardening
- **Compliance adherence** with SOC 2 and regulatory requirements
- **Scalability** to support enterprise customer growth

## 2. Infrastructure Architecture

### 2.1 Multi-Cloud Strategy

#### 2.1.1 Primary Cloud Provider (AWS)
```yaml
# Primary Production Environment
primary_cloud:
  provider: AWS
  region: us-east-1
  availability_zones: [us-east-1a, us-east-1b, us-east-1c]
  
  infrastructure:
    compute:
      - EKS cluster (Kubernetes 1.27)
      - EC2 instances (c5.large to c5.4xlarge)
      - Auto Scaling Groups
      - Application Load Balancers
    
    storage:
      - RDS PostgreSQL Multi-AZ
      - ElastiCache Redis Cluster
      - S3 buckets with versioning
      - EBS volumes with encryption
    
    networking:
      - VPC with private/public subnets
      - NAT Gateways
      - Internet Gateway
      - Route 53 DNS
    
    security:
      - AWS WAF
      - AWS Shield Advanced
      - AWS KMS for encryption
      - AWS Secrets Manager

2.1.2 Disaster Recovery Environment (Azure)
# DR Environment Configuration
disaster_recovery:
  provider: Azure
  region: East US 2
  
  infrastructure:
    compute:
      - AKS cluster
      - Virtual Machine Scale Sets
      - Azure Load Balancer
    
    storage:
      - Azure Database for PostgreSQL
      - Azure Cache for Redis
      - Azure Blob Storage
    
    networking:
      - Virtual Network (VNet)
      - Azure DNS
      - ExpressRoute connection

2.2 Kubernetes Cluster Configuration
2.2.1 Production Cluster Setup
# production-cluster.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shadow-ai-prod
  labels:
    environment: production
    app: shadow-ai-detector

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: shadow-ai-prod
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
        version: v1
    spec:
      serviceAccountName: shadow-ai-api
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 2000
      containers:
      - name: api
        image: shadowai/api-service:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-credentials
              key: url
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 4Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true

---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: shadow-ai-prod
spec:
  selector:
    app: api-service
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: shadow-ai-prod
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - api.shadowaidetector.com
    secretName: api-tls-cert
  rules:
  - host: api.shadowaidetector.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80

3. Deployment Pipeline
3.1 CI/CD Pipeline Architecture
graph LR
    A[Developer Push] --> B[GitHub Actions]
    B --> C[Build & Test]
    C --> D[Security Scan]
    D --> E[Build Container]
    E --> F[Push to Registry]
    F --> G[Deploy to Staging]
    G --> H[Integration Tests]
    H --> I[Security Tests]
    I --> J[Performance Tests]
    J --> K[Approval Gate]
    K --> L[Deploy to Production]
    L --> M[Health Checks]
    M --> N[Monitoring]

3.2 GitHub Actions Deployment Workflow
3.2.1 Production Deployment Pipeline
# .github/workflows/deploy-production.yml
name: Production Deployment

on:
  push:
    tags:
      - 'v*'

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: shadowai/detector

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  build:
    needs: security-scan
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Log in to Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=tag
            type=sha,prefix={{branch}}-
      
      - name: Build and push Docker image
        id: build
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --region us-east-1 --name shadow-ai-staging
      
      - name: Deploy to staging
        run: |
          envsubst < k8s/staging/deployment.yaml | kubectl apply -f -
          kubectl rollout status deployment/api-service -n shadow-ai-staging --timeout=600s
        env:
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
          IMAGE_DIGEST: ${{ needs.build.outputs.image-digest }}

  integration-tests:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run integration tests
        run: npm run test:integration
        env:
          TEST_API_URL: https://staging-api.shadowaidetector.com
          TEST_API_KEY: ${{ secrets.STAGING_API_KEY }}

  deploy-production:
    needs: [build, integration-tests]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.PROD_AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.PROD_AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --region us-east-1 --name shadow-ai-production
      
      - name: Blue-Green Deployment
        run: |
          ./scripts/blue-green-deploy.sh
        env:
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
          NAMESPACE: shadow-ai-prod
          SERVICE_NAME: api-service
      
      - name: Post-deployment verification
        run: |
          ./scripts/post-deploy-checks.sh
        env:
          API_URL: https://api.shadowaidetector.com
          HEALTH_CHECK_TIMEOUT: 300

  notify:
    needs: [deploy-production]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          channel: '#deployments'
          webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
          fields: repo,message,commit,author,action,eventName,ref,workflow

3.3 Blue-Green Deployment Script
3.3.1 Blue-Green Deployment Implementation
#!/bin/bash
# scripts/blue-green-deploy.sh

set -euo pipefail

# Configuration
NAMESPACE=${NAMESPACE:-shadow-ai-prod}
SERVICE_NAME=${SERVICE_NAME:-api-service}
IMAGE_TAG=${IMAGE_TAG}
HEALTH_CHECK_TIMEOUT=${HEALTH_CHECK_TIMEOUT:-300}

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

log() {
    echo -e "${GREEN}[$(date +'%Y-%m-%d %H:%M:%S')] $1${NC}"
}

error() {
    echo -e "${RED}[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1${NC}" >&2
}

warn() {
    echo -e "${YELLOW}[$(date +'%Y-%m-%d %H:%M:%S')] WARNING: $1${NC}"
}

# Determine current and target environments
current_env=$(kubectl get service $SERVICE_NAME -n $NAMESPACE -o jsonpath='{.spec.selector.version}' || echo "blue")
if [ "$current_env" = "blue" ]; then
    target_env="green"
else
    target_env="blue"
fi

log "Current environment: $current_env"
log "Target environment: $target_env"
log "Deploying image: $IMAGE_TAG"

# Deploy to target environment
log "Deploying to $target_env environment..."

# Update deployment manifest with new image and environment
envsubst << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${SERVICE_NAME}-${target_env}
  namespace: ${NAMESPACE}
  labels:
    app: ${SERVICE_NAME}
    version: ${target_env}
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
  selector:
    matchLabels:
      app: ${SERVICE_NAME}
      version: ${target_env}
  template:
    metadata:
      labels:
        app: ${SERVICE_NAME}
        version: ${target_env}
    spec:
      containers:
      - name: api
        image: ${IMAGE_TAG}
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: "production"
        - name: DEPLOYMENT_ENVIRONMENT
          value: "${target_env}"
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 4Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
EOF

# Wait for deployment to be ready
log "Waiting for $target_env deployment to be ready..."
kubectl rollout status deployment/${SERVICE_NAME}-${target_env} -n $NAMESPACE --timeout=${HEALTH_CHECK_TIMEOUT}s

# Verify health of new deployment
log "Performing health checks on $target_env environment..."
kubectl run health-check-${target_env} --rm -i --restart=Never --image=curlimages/curl -- \
  curl -f http://${SERVICE_NAME}-${target_env}.${NAMESPACE}.svc.cluster.local/health

if [ $? -ne 0 ]; then
    error "Health check failed for $target_env environment"
    exit 1
fi

# Run smoke tests
log "Running smoke tests against $target_env environment..."
./scripts/smoke-tests.sh http://${SERVICE_NAME}-${target_env}.${NAMESPACE}.svc.cluster.local

if [ $? -ne 0 ]; then
    error "Smoke tests failed for $target_env environment"
    exit 1
fi

# Switch traffic to new environment
log "Switching traffic to $target_env environment..."
kubectl patch service $SERVICE_NAME -n $NAMESPACE -p '{"spec":{"selector":{"version":"'$target_env'"}}}'

# Wait for traffic to stabilize
log "Waiting for traffic to stabilize..."
sleep 30

# Verify production health
log "Verifying production health after traffic switch..."
for i in {1..10}; do
    if curl -f https://api.shadowaidetector.com/health; then
        log "Production health check $i/10 passed"
        break
    else
        error "Production health check $i/10 failed"
        if [ $i -eq 10 ]; then
            error "All production health checks failed, rolling back..."
            kubectl patch service $SERVICE_NAME -n $NAMESPACE -p '{"spec":{"selector":{"version":"'$current_env'"}}}'
            exit 1
        fi
        sleep 10
    fi
done

# Scale down old environment
log "Scaling down $current_env environment..."
kubectl scale deployment ${SERVICE_NAME}-${current_env} -n $NAMESPACE --replicas=1

log "Blue-green deployment completed successfully!"
log "Active environment: $target_env"
log "Standby environment: $current_env (scaled to 1 replica)"

4. Environment Configuration
4.1 Environment-Specific Configurations
4.1.1 Development Environment
# environments/development.yaml
environment: development
domain: dev.shadowaidetector.com

database:
  host: localhost
  port: 5432
  database: shadow_ai_dev
  ssl: false
  pool_size: 5

redis:
  host: localhost
  port: 6379
  cluster: false

logging:
  level: debug
  format: json
  outputs: [console]

security:
  cors_origins: ["http://localhost:3000", "http://localhost:8080"]
  csrf_enabled: false
  rate_limiting:
    enabled: true
    requests_per_minute: 1000

integrations:
  microsoft365:
    client_id: dev-client-id
    tenant_id: dev-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read"]
  
  slack:
    client_id: dev-slack-client-id
    scopes: ["channels:read", "chat:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 1.0

4.1.2 Staging Environment
# environments/staging.yaml
environment: staging
domain: staging.shadowaidetector.com

database:
  host: staging-db.cluster-xyz.us-east-1.rds.amazonaws.com
  port: 5432
  database: shadow_ai_staging
  ssl: true
  ssl_mode: require
  pool_size: 10

redis:
  host: staging-redis.xyz.cache.amazonaws.com
  port: 6379
  cluster: true
  ssl: true

logging:
  level: info
  format: json
  outputs: [console, cloudwatch]

security:
  cors_origins: ["https://staging-app.shadowaidetector.com"]
  csrf_enabled: true
  rate_limiting:
    enabled: true
    requests_per_minute: 500

integrations:
  microsoft365:
    client_id: staging-client-id
    tenant_id: staging-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read", "https://graph.microsoft.com/User.Read"]
  
  slack:
    client_id: staging-slack-client-id
    scopes: ["channels:read", "chat:read", "files:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 0.1
  
compliance:
  data_retention_days: 30
  audit_logging: enabled
  encryption_at_rest: enabled

4.1.3 Production Environment
# environments/production.yaml
environment: production
domain: shadowaidetector.com

database:
  host: prod-db.cluster-abc.us-east-1.rds.amazonaws.com
  port: 5432
  database: shadow_ai_production
  ssl: true
  ssl_mode: require
  pool_size: 20
  backup_retention: 30
  multi_az: true

redis:
  host: prod-redis.abc.cache.amazonaws.com
  port: 6379
  cluster: true
  ssl: true
  backup_enabled: true

logging:
  level: warn
  format: json
  outputs: [console, cloudwatch, datadog]

security:
  cors_origins: ["https://app.shadowaidetector.com"]
  csrf_enabled: true
  rate_limiting:
    enabled: true
    requests_per_minute: 100
  waf_enabled: true
  ddos_protection: true

integrations:
  microsoft365:
    client_id: prod-client-id
    tenant_id: prod-tenant-id
    scopes: ["https://graph.microsoft.com/Mail.Read", "https://graph.microsoft.com/User.Read"]
  
  slack:
    client_id: prod-slack-client-id
    scopes: ["channels:read", "chat:read", "files:read", "users:read"]

monitoring:
  metrics_enabled: true
  tracing_enabled: true
  sampling_rate: 0.01
  alerting_enabled: true
  
compliance:
  data_retention_days: 2555  # 7 years
  audit_logging: enabled
  encryption_at_rest: enabled
  soc2_controls: enabled
  gdpr_compliance: enabled
  backup_encryption: enabled

4.2 Secrets Management
4.2.1 AWS Secrets Manager Configuration
#!/bin/bash
# scripts/setup-secrets.sh

# Database credentials
aws secretsmanager create-secret \
  --name "shadow-ai/production/database" \
  --description "Production database credentials" \
  --secret-string '{
    "username": "shadow_ai_prod",
    "password": "'"$(openssl rand -base64 32)"'",
    "host": "prod-db.cluster-abc.us-east-1.rds.amazonaws.com",
    "port": "5432",
    "database": "shadow_ai_production"
  }'

# Redis credentials
aws secretsmanager create-secret \
  --name "shadow-ai/production/redis" \
  --description "Production Redis credentials" \
  --secret-string '{
    "host": "prod-redis.abc.cache.amazonaws.com",
    "port": "6379",
    "auth_token": "'"$(openssl rand -base64 32)"'"
  }'

# JWT signing key
aws secretsmanager create-secret \
  --name "shadow-ai/production/jwt-key" \
  --description "JWT signing key" \
  --secret-string '{
    "key": "'"$(openssl rand -base64 64)"'"
  }'

# Microsoft 365 integration
aws secretsmanager create-secret \
  --name "shadow-ai/production/microsoft365" \
  --description "Microsoft 365 integration credentials" \
  --secret-string '{
    "client_id": "12345678-1234-1234-1234-123456789012",
    "client_secret": "client-secret-here",
    "tenant_id": "87654321-4321-4321-4321-210987654321"
  }'

# Slack integration
aws secretsmanager create-secret \
  --name "shadow-ai/production/slack" \
  --description "Slack integration credentials" \
  --secret-string '{
    "client_id": "1234567890.1234567890",
    "client_secret": "slack-client-secret-here",
    "signing_secret": "slack-signing-secret-here"
  }'

4.2.2 Kubernetes Secret Integration
# k8s/secrets/external-secrets.yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-manager
  namespace: shadow-ai-prod
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        secretRef:
          accessKeyID:
            name: awssm-secret
            key: access-key
          secretAccessKey:
            name: awssm-secret
            key: secret-access-key

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: shadow-ai-prod
spec:
  refreshInterval: 15s
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: database-credentials
    creationPolicy: Owner
  data:
  - secretKey: url
    remoteRef:
      key: shadow-ai/production/database
      property: url
  - secretKey: username
    remoteRef:
      key: shadow-ai/production/database
      property: username
  - secretKey: password
    remoteRef:
      key: shadow-ai/production/database
      property: password

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: integration-secrets
  namespace: shadow-ai-prod
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: integration-secrets
    creationPolicy: Owner
  data:
  - secretKey: microsoft365-client-id
    remoteRef:
      key: shadow-ai/production/microsoft365
      property: client_id
  - secretKey: microsoft365-client-secret
    remoteRef:
      key: shadow-ai/production/microsoft365
      property: client_secret
  - secretKey: slack-client-id
    remoteRef:
      key: shadow-ai/production/slack
      property: client_id
  - secretKey: slack-client-secret
    remoteRef:
      key: shadow-ai/production/slack
      property: client_secret

5. Database Migration and Management
5.1 Database Migration Strategy
5.1.1 Migration Pipeline
// migrations/20250912_001_initial_schema.js
exports.up = async function(knex) {
  // Create tenants table
  await knex.schema.createTable('tenants', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.string('name', 255).notNullable();
    table.string('domain', 255).unique().notNullable();
    table.jsonb('settings').defaultTo('{}');
    table.timestamps(true, true);
    
    table.index(['domain']);
  });
  
  // Create users table
  await knex.schema.createTable('users', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.string('email', 255).notNullable();
    table.string('password_hash', 255);
    table.string('first_name', 100);
    table.string('last_name', 100);
    table.string('role', 50).notNullable();
    table.jsonb('permissions').defaultTo('[]');
    table.timestamp('last_login');
    table.boolean('active').defaultTo(true);
    table.timestamps(true, true);
    
    table.unique(['tenant_id', 'email']);
    table.index(['tenant_id', 'role']);
    table.index(['email']);
  });
  
  // Create incidents table
  await knex.schema.createTable('incidents', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.string('user_id', 255);
    table.string('platform', 50).notNullable();
    table.integer('risk_score').notNullable();
    table.string('severity', 20).notNullable();
    table.boolean('has_ai_usage').defaultTo(false);
    table.string('ai_service', 50);
    table.jsonb('evidence').defaultTo('{}');
    table.text('content_hash');
    table.string('status', 20).defaultTo('open');
    table.uuid('resolved_by');
    table.timestamp('resolved_at');
    table.timestamps(true, true);
    
    table.index(['tenant_id', 'created_at']);
    table.index(['tenant_id', 'risk_score']);
    table.index(['tenant_id', 'platform']);
    table.index(['tenant_id', 'status']);
    table.index(['has_ai_usage', 'ai_service']);
  });
  
  // Create audit_logs table
  await knex.schema.createTable('audit_logs', function(table) {
    table.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    table.uuid('tenant_id').references('id').inTable('tenants').onDelete('CASCADE');
    table.uuid('user_id');
    table.string('action', 100).notNullable();
    table.string('resource_type', 50);
    table.uuid('resource_id');
    table.jsonb('details');
    table.inet('ip_address');
    table.text('user_agent');
    table.timestamp('created_at').defaultTo(knex.fn.now());
    
    table.index(['tenant_id', 'created_at']);
    table.index(['user_id', 'action']);
    table.index(['resource_type', 'resource_id']);
  });
};

exports.down = async function(knex) {
  await knex.schema.dropTableIfExists('audit_logs');
  await knex.schema.dropTableIfExists('incidents');
  await knex.schema.dropTableIfExists('users');
  await knex.schema.dropTableIfExists('tenants');
};

5.1.2 Migration Deployment Script
#!/bin/bash
# scripts/migrate-database.sh

set -euo pipefail

ENVIRONMENT=${1:-staging}
DRY_RUN=${2:-false}

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

error() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] ERROR: $1" >&2
    exit 1
}

# Load environment configuration
case $ENVIRONMENT in
    "staging")
        DB_HOST="staging-db.cluster-xyz.us-east-1.rds.amazonaws.com"
        DB_NAME="shadow_ai_staging"
        ;;
    "production")
        DB_HOST="prod-db.cluster-abc.us-east-1.rds.amazonaws.com"
        DB_NAME="shadow_ai_production"
        ;;
    *)
        error "Invalid environment: $ENVIRONMENT"
        ;;
esac

# Get database credentials from AWS Secrets Manager
log "Retrieving database credentials from AWS Secrets Manager..."
DB_CREDENTIALS=$(aws secretsmanager get-secret-value \
    --secret-id "shadow-ai/${ENVIRONMENT}/database" \
    --query SecretString --output text)

DB_USER=$(echo $DB_


