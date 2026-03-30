# Config Server

Microservicio de **configuración centralizada** para el sistema bancario BancarySystem. Implementado con Spring Cloud Config Server, proporciona una fuente única de verdad para las configuraciones de todos los microservicios del ecosistema.

## 📋 Descripción

Config Server es un servidor de configuración centralizado que gestiona las propiedades de configuración para todos los microservicios de la plataforma BancarySystem. Utiliza el perfil `native` para servir archivos YAML desde el sistema de archivos local, permitiendo fácil mantenimiento y versionamiento de configuraciones.

## 🏗️ Arquitectura Técnica

- **Framework**: Spring Boot 3.2.5
- **Spring Cloud**: 2023.0.1
- **Java**: JDK 17
- **Puerto**: 8888
- **Perfil Activo**: `native` (búsqueda de archivos locales)
- **Ubicación de Configuraciones**: `classpath:/config-repo`

## 📦 Microservicios Configurados

El servidor proporciona configuraciones para los siguientes microservicios:

| Servicio | Archivo |
|----------|---------|
| API Gateway | `apigateway.yml` |
| Auth Service | `authservice.yml` |
| Account Service | `accountservice.yml` |
| Customer Service | `customerservice.yml` |
| Transaction Service | `transactionservice.yml` |
| Card Service | `cardservice.yml` |
| Debit Card Service | `debitcardservice.yml` |
| Credit Service | `creditservice.yml` |
| Yanki Service | `yankiservice.yml` |
| Eureka Server | `eurekaserver.yml` |

## 🚀 Inicio Rápido

### Prerrequisitos
- JDK 17+
- Maven 3.6+

### Compilación
```bash
mvn clean install
```

### Ejecución
```bash
mvn spring-boot:run
```

O ejecutar el JAR generado:
```bash
java -jar target/configserver-0.0.1-SNAPSHOT.jar
```

## 📡 Endpoints

### Obtener Configuración
```
GET http://localhost:8888/{application}/{profile}
GET http://localhost:8888/{application}/{profile}/{label}
```

**Ejemplos:**
```bash
# Obtener configuración de API Gateway
curl http://localhost:8888/apigateway/default

# Obtener configuración de Auth Service
curl http://localhost:8888/authservice/default

# Obtener configuración de Account Service
curl http://localhost:8888/accountservice/default
```

### Health Check
```
GET http://localhost:8888/actuator/health
```

## 🔧 Configuración

El servidor está configurado con:
- **Health endpoints** habilitados con detalles completos
- **Management endpoints** expuestos en `/actuator`
- **Búsqueda nativa** de archivos YAML en la carpeta `config-repo`

### Archivo de Configuración Principal
`src/main/resources/application.yaml`

```yaml
server:
  port: 8888
spring:
  application:
    name: configserver
  cloud:
    config:
      server:
        native:
          search-locations: classpath:/config-repo
  profiles:
    active: native
```

## 🐳 Docker

Se incluye un `Dockerfile` para desplegar el servicio en contenedores.

```bash
docker build -t configserver:latest .
docker run -p 8888:8888 configserver:latest
```

## 🧪 Testing

Los tests están configurados para saltarse durante la compilación (skipTests: true en pom.xml).

Para ejecutar los tests manualmente:
```bash
mvn test
```

## 📚 Dependencias Principales

- **spring-boot-starter**: Fundamentos de Spring Boot
- **spring-cloud-config-server**: Servidor de configuración centralizado
- **spring-boot-starter-actuator**: Endpoints de monitoreo y health checks
- **spring-boot-starter-test**: Framework de testing

## 🔐 Notas de Seguridad

- El servidor actual utiliza el perfil `native` (archivos locales)
- Para producción, considerar cambiar a Git repository con credentials seguros
- Proteger los endpoints de configuración con autenticación y autorización

## 📄 Licencia

Proyecto interno NTTData - BancarySystem

## 👥 Equipo

Proyecto desarrollado como parte del sistema bancario BancarySystem
