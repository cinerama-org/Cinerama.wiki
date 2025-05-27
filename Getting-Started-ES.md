# 🚀 Comenzando con Cinerama

Esta guía te ayudará a poner en marcha Cinerama en tu sistema rápidamente.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Java 17** (JDK)
- **Maven** (recomendado 3.6+)
- **Node.js** (v16.0 o superior) y **npm**
- **MySQL** (recomendado 8.0+)
- **Git** para control de versiones

## Instalación Rápida

### 1. Clona el Repositorio

```bash
git clone https://github.com/BruGeth/Cinerama.git
cd Cinerama
git checkout develop
```

### 2. Configuración del Backend

Navega al directorio del backend e instala las dependencias:

```bash
cd backend
mvn clean install
```

### 3. Configuración de la Base de Datos

Crea el archivo `application-local.yml` en `backend/src/main/resources/`:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/cinerama_db
    username: tu_usuario_mysql
    password: tu_contraseña_mysql
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect

jwt:
  secret: tu_clave_secreta_jwt
  expiration: 86400000
```

### 4. Inicia el Backend

```bash
cd backend
mvn spring-boot:run
```

El backend se ejecutará en `http://localhost:8080`

### 5. Configuración del Frontend

En una nueva terminal, navega al directorio del frontend:

```bash
cd frontend
npm install
npm start
```

El frontend se ejecutará en `http://localhost:3000`

Visita `http://localhost:3000` para ver Cinerama en acción.

## Próximos Pasos

- [Configura tu sistema](Configuration-ES) para uso en producción
- Explora la [Referencia de API](API-Reference-ES) para integración
- Consulta nuestras [Preguntas Frecuentes](FAQ-ES) para dudas comunes

## Solución de Problemas

¿Tienes problemas? Consulta nuestras [Preguntas Frecuentes](FAQ-ES) o [crea un issue](https://github.com/tu-usuario/cinerama/issues) en GitHub.

---

*[View in English](Getting-Started)*