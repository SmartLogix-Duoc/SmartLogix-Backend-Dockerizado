# SmartLogix — Guía de Dockerización

## Estructura del repo SmartLogix-Backend-Dockerizado

```
SmartLogix-Backend-Dockerizado/
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── envs/
│   ├── .env.auth
│   ├── .env.inventario
│   ├── .env.pedidos
│   └── .env.envios
└── README-DOCKER.md
```

## Dónde va cada archivo

### En cada repo de microservicio:
- `Dockerfile` → en la raíz del repo
- `.dockerignore` → en la raíz del repo
- `.github/workflows/deploy-<nombre>.yml` → GitHub Action

### En SmartLogix-Backend-Dockerizado:
- `docker-compose.yml`
- `nginx/nginx.conf`
- `envs/.env.<servicio>` (con valores reales, NUNCA subir a git)

## Pasos para levantar todo

### 1. Completar los .env en la carpeta envs/
Llenar los valores reales en cada .env.

### 2. Levantar el stack completo
```bash
docker compose up -d
```

### 3. Ver logs de un servicio
```bash
docker logs smartlogix_pedidos -f
```

### 4. Detener todo
```bash
docker compose down
```

## CI/CD — GitHub Actions

Cada microservicio tiene su propio workflow en `.github/workflows/`.
Cuando haces push a `main`, automáticamente:
1. Compila el proyecto
2. Construye la imagen Docker
3. La sube a ghcr.io

El compose siempre descarga el `:latest` — solo necesitas hacer
`docker compose pull && docker compose up -d` para actualizar.

## Health Checks

Los servicios Java necesitan el actuator de Spring Boot.
Agregar en cada `pom.xml` si no está:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Y en `application.properties`:
```properties
management.endpoints.web.exposure.include=health
management.endpoint.health.show-details=never
```