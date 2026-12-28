# Contribuir a los proyectos de Adriyache32

## Guía General

1. **Fork** el repositorio
2. **Rama**: `git checkout -b feature/mi-mejora` o `fix/mi-bug`
3. **Desarrolla** siguiendo el estilo del proyecto
4. **Testea** localmente (ver sandbox para dondefelipe)
5. **Commit**: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`
6. **Push** y abre **Pull Request**

## Estándares por Proyecto

### dondefelipe
- Sandbox obligatorio: `http://localhost:8000/panel-profe.html`
- No tocar `firebase/firestore.rules` sin revisión de seguridad
- Sanitizar con `esc()` antes de `innerHTML`
- Ver [CONTRIBUTING.md](https://github.com/Adriyache32/dondefelipe/blob/main/CONTRIBUTING.md)

### ai-cli-launcher
- `flake8` pasa
- Type hints en funciones nuevas
- Tests para nueva funcionalidad

### mc-server-monitor
- `flake8` + `pytest` pasan
- Docker build exitoso
- Validar RCON commands

### android-unlock-toolkit
- **Leer SECURITY.md primero**
- Solo dispositivos propios en tests
- flake8 pasa

### MojoLauncher
- Gradle build pasa
- Android tests pasan
- LGPL-3.0 compatible

## Convención de Commits

```
tipo(ámbito): descripción corta (max 72 chars)

Tipos: feat, fix, refactor, docs, chore, security, perf, test
Ejemplos:
  feat(mercado): añadir filtro pedidos > 2h
  fix(ruleta): corregir cálculo hash casilla 9a
  security(df): añadir esc() centralizado
  docs: actualizar README dondefelipe
```

## PR Checklist

- [ ] Tests pasan
- [ ] Lint pasa
- [ ] CHANGELOG.md actualizado
- [ ] Sin `console.log` / `print` de debug
- [ ] Variables sanitizadas
- [ ] Docs actualizadas si aplica
