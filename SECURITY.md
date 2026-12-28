# Política de Seguridad - Adriyache32 Organization

## Reportar Vulnerabilidades

**NO abras issues públicos** para vulnerabilidades de seguridad.

Envía un email a: **diaz.adriel.n@protonmail.com**

Incluye:
- Descripción detallada de la vulnerabilidad
- Pasos para reproducir
- Impacto potencial (CVSS si es posible)
- Sugerencia de mitigación/fix
- Tu información de contacto para coordinación

## Tiempos de Respuesta

- **Reconocimiento**: < 24 horas
- **Evaluación inicial**: < 72 horas  
- **Fix crítico**: < 7 días
- **Fix medio/bajo**: < 30 días
- **Disclosure coordinado**: Tras fix + 14 días

## Alcance

Esta política cubre todos los repositorios públicos bajo `Adriyache32/*`:

### Proyectos Críticos (Alta prioridad)
- **dondefelipe** - Datos de estudiantes, economía gamificada, Firebase
- **android-unlock-toolkit** - Herramienta root/unlock, ADB/Fastboot, riesgo físico
- **MojoLauncher** - Fork PojavLauncher, distribución APK

### Proyectos Estándar
- **ai-cli-launcher** - Integración APIs IA, claves en env vars
- **mc-server-monitor** - RCON, credenciales servidor Minecraft
- **Adriyache32.github.io** - Landing estática

## Medidas de Seguridad Implementadas

### dondefelipe
- Reglas Firestore atómicas (`ops` counter + validación cruzada)
- Mercado retenido/congelado (autorización profe obligatoria)
- Ruleta suspendida (hash predecible)
- Sanitización centralizada `esc()` en `firebase/df.js`
- Bridge Minecraft: Origin check + CSRF token
- Sin claves sensibles en localStorage

### android-unlock-toolkit
- Análisis de riesgo obligatorio (0-100) antes de operaciones
- Backup automático antes de unlock
- Botón de pánico (restaura backup + detiene todo)
- Validación integridad binarios ADB/Fastboot
- Solo dispositivos propios (documentado)

### ai-cli-launcher
- Claves API solo en variables de entorno
- Modo offline (Ollama) por defecto
- No telemetría, no tracking

### mc-server-monitor
- Credenciales RCON en env vars / config.yaml (no hardcoded)
- Validación inputs antes de enviar comandos

## Versiones Soportadas

| Proyecto | Versión | Estado |
|----------|---------|--------|
| dondefelipe | main | ✅ Activo |
| android-unlock-toolkit | main | ✅ Activo |
| MojoLauncher | v3_openjdk | ✅ Activo |
| ai-cli-launcher | main | ✅ Activo |
| mc-server-monitor | main | ✅ Activo |

## Hallazgos Recientes

- **2026-10**: Auditoría completa dondefelipe (`docs/auditoria/AUDITORIA-2026-10-27.md`)
  - 5 componentes sólidos, 2 refactor, 4 críticos (XSS, Bridge, localStorage, duplicación precio)
  - 7 issues accionables priorizados
  - Reglas Firestore 900+ líneas validadas

## Coordinación

Para vulnerabilidades que afecten múltiples proyectos, coordinaremos disclosure unificado.
Contacto: **diaz.adriel.n@protonmail.com** (PGP key disponible on request)

---

**Gracias por ayudar a mantener seguros nuestros proyectos.**
