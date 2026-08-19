# Definicion de Hechos — Devil's Chess

## Que significa "Hecho"?

Una tarea o historia de usuario se considera **HECHA** cuando cumple TODOS estos criterios:

### Criterios de aceptacion

- [ ] El codigo compila sin errores ni warnings criticos
- [ ] La funcionalidad funciona como se describe en la historia de usuario
- [ ] No hay bugs conocidos que impidan el uso normal
- [ ] El codigo esta en el repositorio (commiteado en la rama correspondiente)
- [ ] El codigo es legible y sigue las convenciones del proyecto

### Criterios de calidad

- [ ] No hay codigo duplicado innecesario
- [ ] Los nombres de clases y metodos son descriptivos
- [ ] Los metodos tienen un solo proposito (responsabilidad unica)
- [ ] El codigo se puede entender sin comentarios excesivos

### Criterios de integracion

- [ ] La funcionalidad no rompe funcionalidades existentes
- [ ] Se probo al menos manualmente en el estado actual del juego
- [ ] Esta documentado en el README del sprint correspondiente

---

## Convenciones de codigo

### Nomenclatura

| Elemento | Convencion | Ejemplo |
|---|---|---|
| Clases | PascalCase | `MoveValidator`, `DevilAI` |
| Metodos | camelCase | `getLegalMoves()`, `isInCheck()` |
| Variables | camelCase | `fromRow`, `pieceColor` |
| Constantes | UPPER_SNAKE | `BOARD_SIZE`, `MAX_DEPTH` |
| Enums | PascalCase para tipo, UPPER para valores | `Piece.Type.KNIGHT` |

### Estructura de paquetes

```
src/
├── engine/     # Logica pura del ajedrez (sin dependencias de UI)
├── ai/         # Inteligencia artificial
├── ui/         # Interfaz grafica (Swing)
└── story/      # Narrativa y dialogos
```

### Regla de oro

> **El motor de ajedrez (engine/) NO puede importar nada de ui/ ni de story/.**
> La logica del juego debe ser independiente de como se muestra en pantalla.

---

## Flujo de trabajo (Git)

1. Crear rama para la tarea: `git checkout -b tarea/HU-01-movimientos-basicos`
2. Hacer cambios y commitear con mensajes descriptivos
3. Push a origin
4. Crear Pull Request
5. Otro integrante revisa y aprueba
6. Merge a main

### Formato de commits

```
tipo(HU-XX): descripcion corta

Ejemplos:
feat(HU-01): implementar movimientos del peon
fix(HU-03): corregir deteccion de jaque en columna
docs(HU-20): agregar texto de pantalla de intro
```
