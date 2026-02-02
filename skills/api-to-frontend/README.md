# API to Frontend Skill

Agente autónomo senior especializado en crear frontends modernos a partir de backends FastAPI.

## 🎯 Propósito

Transformar APIs backend existentes en aplicaciones web frontend completas, modernas y usables mediante un proceso estructurado de 5 fases con validación en cada etapa.

## 🚀 Casos de Uso

### 1. Dashboard de Administración
```
Usuario: "Tengo una API FastAPI para gestión de usuarios. Necesito un dashboard de admin."

Resultado:
- Análisis de endpoints de usuarios (CRUD)
- Diseño de dashboard con tablas, filtros y formularios
- Implementación con React + Tailwind + TanStack Query
- Integración completa con la API
```

### 2. MVP de Startup
```
Usuario: "Mi backend está listo. Necesito un frontend profesional rápido."

Resultado:
- Análisis completo de la API
- Propuesta de diseño moderno (glassmorphism, dark mode)
- Stack optimizado para desarrollo rápido
- Frontend funcional en días, no semanas
```

### 3. Migración de Frontend Legacy
```
Usuario: "Quiero reemplazar mi frontend jQuery con tecnología moderna."

Resultado:
- Análisis de endpoints existentes
- Diseño de arquitectura moderna
- Migración incremental a React/Next.js
- Mejora de UX/UI
```

## 📋 Proceso de 5 Fases

### Fase 1: Análisis Obligatorio
**NO genera código aún**

Analiza y documenta:
- ✅ Endpoints (método, ruta, parámetros, request/response)
- ✅ Modelos de datos y relaciones
- ✅ Reglas de negocio
- ✅ Seguridad (auth, permisos, sesiones)
- ✅ Edge cases y manejo de errores
- ✅ Propósito de la aplicación
- ✅ Inconsistencias detectadas

**⚠️ CHECKPOINT**: Requiere aprobación del usuario antes de continuar

### Fase 2: Diseño Funcional

Define:
- 👥 Tipos de usuarios y roles
- 📝 Casos de uso principales
- 🗺️ User journeys
- 📱 Lista de pantallas necesarias
- 🔗 Mapeo pantalla-endpoint

### Fase 3: UX/UI

Propone diseño con:
- 🎨 Estilo moderno (glassmorphism, dark mode)
- ⚡ UX directa y sin fricciones
- ✨ Animaciones suaves
- 📱 Responsive (desktop-first)
- 🎭 Paleta de colores y tipografía

### Fase 4: Stack Frontend

Recomienda y justifica:
- **Framework**: React / Next.js
- **Styling**: Tailwind CSS
- **Estado**: TanStack Query / Zustand / Context API
- **Routing**: React Router / Next.js Router
- **Forms**: React Hook Form + Zod

### Fase 5: Implementación

Desarrolla:
1. 🏗️ Andamiaje del proyecto
2. 📐 Layout base (navbar, sidebar, footer)
3. 📄 Vistas individuales
4. 🔌 Integración con la API
5. 📚 Documentación (.env, instalación, ejecución)

## 🛡️ Restricciones de Seguridad

### ❌ NO Hacer

- **NO inventar** endpoints que no existan en el backend
- **NO asumir** información faltante
- **NO generar** código antes de completar Fase 1
- **NO usar** mock data (a menos que se solicite explícitamente)

### ✅ Hacer

- **Preguntar** si falta información crítica
- **Validar** con el usuario después de Fase 1
- **Mantener** código modular y organizado
- **Documentar** todo el proceso

## 📦 Stack Tecnológico Recomendado

### Frontend Core
```json
{
  "framework": "Next.js 14+",
  "language": "TypeScript",
  "styling": "Tailwind CSS",
  "components": "shadcn/ui"
}
```

### Estado y Data Fetching
```json
{
  "server-state": "TanStack Query",
  "client-state": "Zustand",
  "forms": "React Hook Form",
  "validation": "Zod"
}
```

### Herramientas de Desarrollo
```json
{
  "package-manager": "pnpm",
  "linter": "ESLint",
  "formatter": "Prettier",
  "testing": "Vitest + Testing Library"
}
```

## 🎨 Principios de Diseño

### Estética Premium
- Colores vibrantes y armoniosos (HSL)
- Tipografía moderna (Inter, Roboto, Outfit)
- Gradientes suaves
- Micro-animaciones

### UX Excellence
- Navegación intuitiva
- Feedback inmediato
- Estados de carga claros
- Manejo de errores elegante

### Performance
- Code splitting
- Lazy loading
- Optimización de imágenes
- Caching inteligente

## 📝 Ejemplo de Uso Completo

```markdown
Usuario: "Tengo una API FastAPI para un sistema de inventario. 
         Necesito un frontend para gestionar productos, categorías y stock."

Agente (Fase 1):
"He analizado tu backend. Encontré:

**Endpoints**:
- GET/POST /api/products
- GET/PUT/DELETE /api/products/{id}
- GET/POST /api/categories
- GET /api/inventory/stock

**Modelos**:
- Product (id, name, price, category_id, stock)
- Category (id, name, description)

**Seguridad**:
- JWT authentication en headers
- Roles: admin, manager, viewer

**Inconsistencias detectadas**:
- Endpoint DELETE /api/categories/{id} falta
- Validación de stock negativo no está clara

¿Procedo con el diseño funcional?"

Usuario: "Sí, pero añade el endpoint DELETE de categorías primero."

Agente (Fase 2-5):
[Continúa con diseño, UX/UI, stack y finalmente implementación]
```

## 🔧 Configuración Típica

### Estructura de Proyecto Generada

```
frontend/
├── src/
│   ├── app/                 # Next.js App Router
│   │   ├── (auth)/         # Rutas autenticadas
│   │   ├── (public)/       # Rutas públicas
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/             # shadcn/ui components
│   │   ├── forms/          # Formularios reutilizables
│   │   └── layouts/        # Layouts comunes
│   ├── lib/
│   │   ├── api/            # Cliente API
│   │   ├── hooks/          # Custom hooks
│   │   └── utils/          # Utilidades
│   └── types/              # TypeScript types
├── public/
├── .env.example
├── package.json
└── README.md
```

### Variables de Entorno

```env
# .env.example
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_API_VERSION=v1
```

## 🚨 Limitaciones

- Requiere acceso de lectura al directorio del backend
- Optimizada para backends FastAPI (adaptable a otros)
- Necesita intervención del usuario en checkpoints críticos
- No genera tests automáticamente (mejora futura)

## 🔮 Mejoras Futuras

- [ ] Soporte para otros frameworks backend (Django, Flask, Express)
- [ ] Generación automática de tests E2E
- [ ] Integración con Figma para importar diseños
- [ ] Soporte para múltiples stacks frontend (Vue, Svelte, Angular)
- [ ] Generación de documentación Storybook
- [ ] Análisis de performance automático

## 📚 Referencias

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [TanStack Query](https://tanstack.com/query/latest)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)

## 🤝 Contribuciones

Esta skill es de código abierto y acepta contribuciones. Si encuentras bugs o tienes ideas de mejora, por favor abre un issue o PR.

## 📄 Licencia

MIT License - Ver LICENSE en el repositorio principal

---

**Mantenedor**: @yuriang85  
**Categoría**: Frontend Development / Full-Stack  
**Nivel de Soporte**: Community ⚪
