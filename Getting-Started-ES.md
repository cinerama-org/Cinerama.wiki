# 🚀 Comenzando con Cinerama

Esta guía te ayudará a poner en marcha Cinerama en tu sistema rápidamente.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Node.js** (v16.0 o superior)
- Gestor de paquetes **npm** o **yarn**
- **Base de datos** (PostgreSQL, MySQL o MongoDB)
- **Git** para control de versiones

## Instalación Rápida

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/cinerama.git
cd cinerama
```

### 2. Instalar Dependencias

```bash
npm install
# o
yarn install
```

### 3. Configuración del Entorno

Crea un archivo `.env` en el directorio raíz:

```env
DATABASE_URL=tu_cadena_de_conexion_base_datos
JWT_SECRET=tu_clave_secreta_jwt
PORT=3000
NODE_ENV=development
```

### 4. Configuración de Base de Datos

```bash
npm run db:migrate
npm run db:seed
```

### 5. Iniciar la Aplicación

```bash
npm run dev
```

¡Visita `http://localhost:3000` para ver Cinerama en acción!

## Próximos Pasos

- [Configura tu sistema](Configuration-ES) para uso en producción
- Explora la [Referencia de API](API-Reference-ES) para integración
- Consulta nuestras [Preguntas Frecuentes](FAQ-ES) para dudas comunes

## Solución de Problemas

¿Tienes problemas? Consulta nuestras [FAQ](FAQ-ES) o [crea un issue](https://github.com/tu-usuario/cinerama/issues) en GitHub.

---

*[View in English](Getting-Started)*