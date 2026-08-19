# Devil's Chess — Ajedrez contra el Diablo

## Descripcion

Juego de ajedrez en Java donde el jugador enfrenta al Diablo (IA). Un angel consejero advierte sobre peligros durante la partida. Inspirado en la pintura "Die Schachspieler" (Los Jugadores de Ajedrez) de Friedrich Moritz August Retzsch (1831), donde Satanás juega ajedrez contra un joven humano por su alma.

## Integrantes

| Nombre | Rol |
|---|---|
| Samuel Soto | Desarrollador — Motor de ajedrez |
| Alejandro | Desarrollador — Interfaz grafica |
| Miguel | Desarrollador — IA del Diablo + Angel |

## Tecnologias

- **Lenguaje:** Java 17+
- **GUI:** Java Swing
- **IA:** Minimax con poda alpha-beta
- **IDE recomendado:** IntelliJ IDEA Community Edition (gratis)

## Estructura del proyecto

```
DevilChess/
├── docs/                    # Documentacion del proyecto
│   ├── README.md
│   ├── PRODUCT_BACKLOG.md
│   ├── DEFINICION_HECHOS.md
│   ├── SPRINT_1.md
│   ├── SPRINT_2.md
│   ├── SPRINT_3.md
│   └── SPRINT_4.md
├── src/
│   ├── Main.java
│   ├── engine/              # Logica del ajedrez
│   │   ├── Piece.java
│   │   ├── Board.java
│   │   ├── MoveValidator.java
│   │   └── GameLogic.java
│   ├── ai/                  # IA del Diablo
│   │   ├── DevilAI.java
│   │   └── DifficultyLevel.java
│   ├── ui/                  # Interfaz grafica
│   │   ├── GameWindow.java
│   │   ├── BoardPanel.java
│   │   ├── IntroScreen.java
│   │   ├── DialogPanel.java
│   │   └── Theme.java
│   └── story/               # Narrativa
│       ├── AngelAdvisor.java
│       ├── Narrator.java
│       └── Dialogues.java
└── resources/
    └── pieces/              # Imagenes de piezas
```

## Como ejecutar

```bash
# Compilar
javac -d out src/**/*.java

# Ejecutar
java -cp out Main
```

## Metodologia

Proyecto desarrollado con **Scrum**, 4 sprints de 1 semana cada uno.
