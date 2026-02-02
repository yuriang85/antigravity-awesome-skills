# Pull Request: Nueva Skill - API to Frontend

## Resumen

Añade la skill **api-to-frontend**: un agente autónomo senior que transforma backends FastAPI en frontends modernos mediante un proceso estructurado de 5 fases.

### Características

- ✅ Análisis exhaustivo de APIs (endpoints, modelos, reglas de negocio)
- ✅ Diseño UX/UI moderno (glassmorphism, dark mode)
- ✅ Stack: React/Next.js + Tailwind CSS + TanStack Query
- ✅ Integración real con la API (sin mocks)
- ✅ Checkpoints de aprobación del usuario

---

## Quality Bar Checklist ✅

- [x] **Standards**: Leído `docs/QUALITY_BAR.md` y `docs/SECURITY_GUARDRAILS.md`
- [x] **Metadata**: Frontmatter válido (verificado con `scripts/validate_skills.py`)
- [x] **Risk Label**: `risk: safe` (lee archivos y genera código frontend)
- [x] **Triggers**: Sección "When to Use" clara y específica
- [x] **Security**: N/A (skill defensiva/constructiva)
- [x] **Local Test**: Verificado localmente
- [x] **Credits**: Skill original (`source: self`)

---

## Tipo de Cambio

- [x] Nueva Skill (Feature)
- [ ] Actualización de Documentación
- [ ] Infraestructura

---

## Detalles Técnicos

### Frontmatter

```yaml
---
name: api-to-frontend
description: Agente Autónomo Senior especializado en crear frontends modernos a partir de backends FastAPI. Ideal para convertir APIs en aplicaciones web completas.
risk: safe
source: self
---
```

### Proceso de 5 Fases

1. **Análisis Obligatorio** → Análisis del backend sin generar código
2. **Diseño Funcional** → Usuarios, casos de uso, flujos
3. **UX/UI** → Propuesta de diseño moderno
4. **Stack Frontend** → Selección técnica justificada
5. **Implementación** → Desarrollo modular documentado

### Restricciones de Seguridad

- ❌ NO inventar endpoints que no existan
- ❌ NO asumir información faltante
- ✅ Código modular y mantenible
- ✅ Requiere aprobación explícita después de Fase 1

---

## Testing

```bash
# Validación ejecutada
python scripts/validate_skills.py
# Resultado: ✅ PASS
```

---

## Casos de Uso

1. **Dev Backend** → API FastAPI + necesita dashboard admin
2. **Startup MVP** → Backend listo + frontend rápido y moderno
3. **Migración** → Reemplazar frontend legacy

---

## Limitaciones Conocidas

- Asume acceso de lectura al directorio del backend
- Optimizada para FastAPI (adaptable a otros frameworks)
- Requiere intervención del usuario en checkpoints

---

**Autor**: @yuriang85  
**Categoría**: Frontend Development / Full-Stack  
**Nivel**: Community ⚪
