# 🤝 Contribuir a Cinerama

Esta guía explica cómo contribuir correctamente al repositorio, incluyendo ramas, commits, PRs y revisión de código.

## 📑 Tabla de Contenidos

- [Flujo de trabajo con Git](#-flujo-de-trabajo-con-git)
  - [Ramas principales](#ramas-principales)
  - [Ramas de desarrollo](#-ramas-de-desarrollo)
- [Convención de commits](#-convención-de-commits)
- [Pasos para colaborar](#-pasos-para-colaborar)
- [Estructura sugerida para Pull Requests](#️-estructura-sugerida-para-pull-requests)
- [Proceso de revisión de Pull Requests](#-proceso-de-revisión-de-pull-requests)
- [Guías de desarrollo](#-guías-de-desarrollo)
  - [Estándares de calidad de código](#estándares-de-calidad-de-código)
  - [Requisitos de documentación](#requisitos-de-documentación)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Reportes de bugs](#-reportes-de-bugs)
- [Solicitudes de funcionalidades](#-solicitudes-de-funcionalidades)
- [Ayuda](#-ayuda)
- [Reconocimiento](#-reconocimiento)

## 🚦 Flujo de trabajo con Git

### Ramas principales

- `main`: código estable en producción
- `develop`: rama base para integrar nuevas funcionalidades
- `release/*`: versiones listas para producción

### 🌱 Ramas de desarrollo

Cada desarrollador debe crear ramas usando el prefijo adecuado según el tipo de trabajo:

| Prefijo de rama | Uso principal | Ejemplo |
|-----------------|---------------|---------|
| `feature/` | Nueva funcionalidad | `feature/seat-selection-ui` |
| `bugfix/` | Corrección de errores en desarrollo | `bugfix/login-failure` |
| `hotfix/` | Correcciones urgentes para producción (`main`) | `hotfix/fix-payment-crash` |
| `chore/` | Tareas de mantenimiento o mejoras menores | `chore/add-eslint-config` |
| `test/` | Experimentación o pruebas temporales | `test/load-testing-checkout` |
| `docs/` | Cambios o adiciones de documentación | `docs/update-readme` |
| `refactor/` | Reorganización o mejora de código sin cambiar funcionalidad | `refactor/checkout-module` |

### Ejemplos:
- `feature/user-authentication`
- `bugfix/payment-validation`
- `hotfix/critical-security-patch`
- `chore/update-dependencies`

## 📝 Convención de commits

Usamos la convención **Conventional Commits**:

```
<tipo>(componente): mensaje breve
```

### Tipos comunes
- `feat`: nueva funcionalidad
- `fix`: corrección de error
- `docs`: documentación
- `style`: formato (sin cambios de lógica)
- `refactor`: reestructuración de código sin cambiar comportamiento
- `test`: pruebas
- `chore`: mantenimiento

### Ejemplos

```
feat(backend): agregar endpoint para crear películas
fix(frontend): corregir bug en formulario de registro
docs: actualizar README con instrucciones de despliegue
```

> 🔤 **Todo debe hacerse en inglés**: nombres de ramas, commits, PRs.

## 🧩 Pasos para colaborar

1. **Clona el repositorio (si aún no lo has hecho)**
   ```bash
   git clone https://github.com/BruGeth/Cinerama.git
   cd cinerama
   ```

2. **Actualiza tu rama local `develop`**
   ```bash
   git checkout develop
   git pull origin develop
   ```

3. **Crea una nueva rama con el prefijo adecuado**
   ```bash
   # Para nuevas funcionalidades
   git checkout -b feature/tu-nueva-funcionalidad

   # Para correcciones de errores
   git checkout -b bugfix/descripcion-del-error

   # Para hotfixes (desde main)
   git checkout main
   git checkout -b hotfix/correccion-critica
   ```

4. **Agrega tus cambios**
   ```bash
   git add .
   ```

5. **Haz commit siguiendo la convención**
   ```bash
   git commit -m "feat(componente): agregar nueva funcionalidad"
   ```

6. **Haz push a tu rama**
   ```bash
   git push origin feature/tu-nueva-funcionalidad
   ```

7. **Crea un Pull Request (PR) hacia `develop`** (o `main` para hotfixes)

## 🛠️ Estructura sugerida para Pull Requests

```markdown
## 📌 Descripción

Incluye un resumen del cambio y el issue relacionado.  
Menciona también cualquier contexto o dependencia relevante.

Closes: #<número-del-issue>

---

## ✅ Checklist

- [ ] El código compila y corre correctamente
- [ ] Todas las pruebas existentes y nuevas pasan
- [ ] Sigue las convenciones/estilo del proyecto
- [ ] Sin console.logs innecesarios ni código comentado
- [ ] Manejo adecuado de errores implementado
- [ ] Diseño responsivo (si aplica)
- [ ] Conectado al backend (si es necesario)

---

## 🧪 Cómo probar

1. Ve a `...`
2. Haz clic en `...`
3. Observa `...`

Proporciona pasos claros o credenciales de prueba si es necesario.

---

## 📷 Capturas de pantalla (si hubo cambios en UI)

| Antes | Después |
|-------|---------|
| ![before](url) | ![after](url) |

---

## 💬 Notas adicionales

- ¿Alguna preocupación, mejoras futuras o deuda técnica a considerar?

```

## 🔍 Proceso de revisión de Pull Requests

### Para colaboradores:
1. Agrega a @Brugeth como revisor
2. Espera la revisión y corrige los cambios solicitados
3. Si el PR es aprobado, puede ser fusionado
4. Si hay errores graves, el PR será cerrado

### Checklist de revisión:
- [ ] El código sigue las convenciones del proyecto
- [ ] Todas las pruebas pasan
- [ ] La documentación está actualizada
- [ ] No hay cambios disruptivos sin discusión
- [ ] El código está correctamente comentado

## 📋 Guías de desarrollo

### Estándares de calidad de código

- **Sigue convenciones de nombres consistentes**
- **Escribe comentarios significativos**
- **Incluye pruebas unitarias para nuevas funcionalidades**
- **Mantén funciones pequeñas y enfocadas**
- **Usa nombres de variables descriptivos**

### Requisitos de documentación

- Actualiza README.md si agregas nuevas funcionalidades
- Agrega comentarios JSDoc para nuevas funciones
- Actualiza la documentación de la API para nuevos endpoints
- Incluye ejemplos en los comentarios del código

## 🐛 Reportes de bugs

Cuando reportes un bug, incluye:

1. **Descripción clara** del problema
2. **Pasos para reproducir** el bug
3. **Comportamiento esperado**
4. **Comportamiento actual**
5. **Capturas de pantalla** si aplica
6. **Detalles del entorno** (SO, navegador, versiones)

> **Los reportes de bugs y solicitudes de funcionalidades deben crearse como Issues en GitHub.**  
> Al crear un nuevo issue, puedes seleccionar la plantilla adecuada (bug report o feature request) directamente desde la página de "New Issue" del repositorio en GitHub.

## 🌟 Solicitudes de funcionalidades

Al sugerir nuevas funcionalidades:

1. **Revisa los issues existentes** para evitar duplicados
2. **Describe claramente el caso de uso**
3. **Explica los beneficios** para los usuarios
4. **Proporciona ejemplos** si es posible

---

*[View in English](Contributing)*