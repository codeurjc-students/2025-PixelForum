# ---------- Stage 1: build the Angular frontend ----------
FROM node:22-alpine AS frontend-build
WORKDIR /frontend

# Copy only the dependency manifests first to take advantage of Docker layer cache
COPY frontend/package*.json ./
RUN npm ci

COPY frontend/ ./
RUN npm run build

# ---------- Stage 2: build the Spring Boot JAR (with the frontend embedded) ----------
FROM maven:3.9-eclipse-temurin-21 AS backend-build
WORKDIR /backend

COPY backend/pom.xml ./
COPY backend/src ./src

# Copy the Angular build output into Spring's static resources folder.
COPY --from=frontend-build /frontend/dist/*/browser/ ./src/main/resources/static/

# The cache mount avoids re-downloading all Maven dependencies on every build
RUN --mount=type=cache,target=/root/.m2 \
	mvn -B package -DskipTests

# ---------- Stage 3: runtime image ----------
FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=backend-build /backend/target/*.jar app.jar

EXPOSE 443

ENTRYPOINT ["java", "-jar", "app.jar"]