# Exercise 03 - Google Cloud Run deployment

## Overview
This application is now configured to work with both:
1. **Local Development**: Docker PostgreSQL container
2. **Production**: Google Cloud SQL

The configuration uses environment variables to switch between environments seamlessly.

## Environment Variables

### Required Environment Variables for Cloud SQL:
- `DB_USER`: Database username
- `DB_PASSWORD`: Database password
- `DB_URL`: JDBC connection URL with Cloud SQL socket factory

### Local Development (Default)
No environment variables needed. Uses defaults:
- `DB_USER=myuser`
- `DB_PASSWORD=mypassword`
- `DB_URL=jdbc:postgresql://localhost:5432/mydatabase`

### Production (Google Cloud SQL)
Set these environment variables:
```bash
export DB_USER=your_db_user
export DB_PASSWORD="your_secure_password"
export DB_URL="jdbc:postgresql:///your-database?cloudSqlInstance=PROJECT_ID:REGION:INSTANCE_NAME&socketFactory=com.google.cloud.sql.postgres.SocketFactory"
export QUARKUS_PROFILE=prod
```

## Connection Methods

### Method 1: Cloud SQL Socket Factory (Recommended for Cloud Run)
This method uses the Google Cloud SQL JDBC Socket Factory to connect securely without needing IP whitelisting.

**JDBC URL Format:**
```
jdbc:postgresql:///<database-name>?cloudSqlInstance=<connection-name>&socketFactory=com.google.cloud.sql.postgres.SocketFactory
```

**Example:**
```
jdbc:postgresql:///mydb?cloudSqlInstance=my-project:us-central1:my-instance&socketFactory=com.google.cloud.sql.postgres.SocketFactory
```

### Method 2: Cloud SQL Proxy (for local testing)
If you want to test Cloud SQL connection locally:

```bash
# Download Cloud SQL Proxy
wget https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy
chmod +x cloud_sql_proxy

# Run the proxy
./cloud_sql_proxy -instances=PROJECT_ID:REGION:INSTANCE_NAME=tcp:5432

# In another terminal, set environment variables
export DB_USER=your_db_user
export DB_PASSWORD="your_secure_password"
export DB_URL="jdbc:postgresql://localhost:5432/your-database"

# Run your application
./mvnw quarkus:dev
```

## Deployment to Cloud Run

### Step 1: Build and push Docker image
```bash
PROJECT_ID="your-project-id"
VERSION="1.0.0"
REGION="your-region"

docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/docker-repo/travel-backend:${VERSION} .
docker push ${REGION}-docker.pkg.dev/${PROJECT_ID}/docker-repo/travel-backend:${VERSION}
```

### Step 2: Deploy to Cloud Run
```bash
gcloud run deploy travel-backend \
    --image ${REGION}-docker.pkg.dev/${PROJECT_ID}/docker-repo/travel-backend:${VERSION} \
    --region ${REGION} \
    --platform managed \
    --allow-unauthenticated \
    --service-account your-service-account@${PROJECT_ID}.iam.gserviceaccount.com \
    --add-cloudsql-instances PROJECT_ID:REGION:INSTANCE_NAME \
    --set-env-vars "DB_USER=your_db_user" \
    --set-env-vars "DB_PASSWORD=your_secure_password" \
    --set-env-vars "DB_URL=jdbc:postgresql:///your-database?cloudSqlInstance=PROJECT_ID:REGION:INSTANCE_NAME&socketFactory=com.google.cloud.sql.postgres.SocketFactory" \
    --set-env-vars "QUARKUS_PROFILE=prod"
```




## IAM Permissions

### Required IAM Role for Service Account
The service account used by Cloud Run must have the following role:
```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:your-service-account@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/cloudsql.client"
```

## Changes Made

### 1. pom.xml
Added Google Cloud SQL JDBC Socket Factory dependency:
```xml
<dependency>
    <groupId>com.google.cloud.sql</groupId>
    <artifactId>cloud-sql-connector-jdbc</artifactId>
    <version>1.20.1</version>
</dependency>
```

### 2. application.yaml
Configured to use environment variables with fallback to local defaults:
```yaml
quarkus:
  datasource:
    db-kind: postgresql
    username: ${DB_USER:myuser}
    password: ${DB_PASSWORD:mypassword}
    jdbc:
      url: ${DB_URL:jdbc:postgresql://localhost:5432/mydatabase}
  hibernate-orm:
    database:
      generation: update
    log:
      sql: true

# Profile-specific configurations
"%prod":
  quarkus:
    datasource:
      username: ${DB_USER}
      password: ${DB_PASSWORD}
      jdbc:
        url: ${DB_URL}
    hibernate-orm:
      database:
        generation: update
      log:
        sql: true
```

### 3. Entity Configuration
Entities use explicit `@Table` annotations:
```java
@Entity
@Table(name = "travel_user")
public class User {
    // ... entity fields
}
```

### 4. .env.example
Created example environment file showing both local and Cloud SQL configurations.