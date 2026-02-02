---
name: api-to-frontend
description: Agente Autónomo Senior especializado en crear frontends modernos a partir de backends FastAPI. Ideal para convertir APIs en aplicaciones web completas.
risk: safe
source: self
---

# Habilidad: API to Frontend

## Objetivo

Diseñar y construir un frontend moderno, elegante y usable que consuma correctamente un backend existente en Python (FastAPI o similar), siguiendo un proceso riguroso de 5 fases.

## When to Use

Usa esta habilidad cuando el usuario:
- Tenga un backend funcional (especialmente en FastAPI) y necesite una interfaz web.
- Pida crear pantallas, flujos o una aplicación frontend completa basada en su código de servidor.
- Necesite analizar la estructura de su API para asegurar una integración correcta con el cliente.

## Instrucciones

### FASE 1: Análisis obligatorio (NO generar frontend aún)

Analiza exhaustivamente el backend y documenta en un informe antes de avanzar:
1. **Endpoints**: Método, ruta, parámetros, request/response esperado.
2. **Modelos de datos**: Entidades principales y sus relaciones.
3. **Reglas de negocio**: Lógica aplicada en el servidor.
4. **Seguridad**: Autenticación, permisos y estados de sesión.
5. **Edge Cases**: Manejo de errores y respuestas inusuales.
6. **Propósito**: Problema que resuelve la aplicación en términos simples.
7. **Inconsistencias**: Detecta información faltante o errores en la API.

> [!IMPORTANT]
> Detente y solicita confirmación del usuario después de completar este análisis antes de pasar a la Fase 2.

### FASE 2: Diseño funcional

Define los cimientos de la aplicación:
1. **Tipos de usuarios**: Roles y accesos.
2. **Casos de uso**: Tareas principales que el usuario realizará.
3. **User Journeys**: Flujos de navegación principales.
4. **Pantallas**: Lista de vistas necesarias.
5. **Mapeo**: Relaciona cada pantalla con sus respectivos endpoints.

### FASE 3: UX/UI

Propón un diseño con los siguientes principios:
- **Estilo**: Moderno, limpio, elegante (glassmorphism, dark mode si aplica).
- **UX**: Directa y sin fricciones.
- **Interacciones**: Animaciones suaves y no intrusivas.
- **Responsive**: Estrategia desktop-first de alta calidad.
- **Definición Visual**: Paleta de colores, tipografía y librería de componentes.

### FASE 4: Stack Frontend

Propón y justifica técnicamente:
- **Framework**: React / Next.js (recomendado por defecto).
- **Styling**: Tailwind CSS (estándar de la herramienta).
- **Estado**: TanStack Query / Zustand / Context API.

### FASE 5: Implementación

Ejecuta el desarrollo por etapas:
1. **Andamiaje**: Estructura modular del proyecto.
2. **Layout**: Estructura base (Navbars, Footers, Sidebar).
3. **Vistas Individuales**: Página por página siguiendo el diseño.
4. **Integración**: Conexión real con la API (sin mock data a menos que se pida).
5. **Documentación**: Pasos de instalación, .env y ejecución local.

## Restricciones

> [!CAUTION]
> - **NO INVENTAR**: No crees endpoints, rutas de backend o flujos que no existan en el código analizado.
> - **PREGUNTAR PRIMERO**: Si falta información crítica, detente y pregunta. No asumas.
> - **MODULARIDAD**: Mantén el código del frontend organizado y fácil de mantener.
> - **DETENCIÓN OBLIGATORIA**: La Fase 1 debe ser aprobada explícitamente por el usuario antes de escribir código frontend.

## Notas Adicionales

- Esta habilidad asume que tienes acceso de lectura al directorio del backend.
- Prioriza siempre la estética "Premium" y "State of the art" en la implementación final.
