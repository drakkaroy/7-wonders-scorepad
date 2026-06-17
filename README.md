# 7 Wonders — Marcador

Una app web ligera (un solo archivo, sin dependencias) para reemplazar la libreta física de conteo de puntos del juego de mesa **7 Wonders**.

![Hecho con HTML/CSS/JS vanilla](https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-c9a227)

## Características

- **Jugadores** — añade de 2 a 7, cada uno con su ficha de color.
- **Las 7 categorías oficiales** de puntuación, cada una con su icono y color del juego:
  - ⚔️ Militar (acepta valores negativos)
  - 🪙 Tesoro — convierte **monedas ÷ 3** automáticamente
  - 🏛️ Maravillas · Civiles · Comercio · Gremios
  - ⚙️ Ciencia
- **Calculadora de Ciencia** — introduce tus símbolos (engranaje / tablilla / compás) y aplica la fórmula real `símbolos² + 7×sets`.
- **Total en vivo** que se recalcula al instante.
- **Resultados** — podio top-3 animado con corona, ranking completo y desglose por categoría.
- **Desempate por monedas**, siguiendo la regla oficial.
- **Guardado automático** en `localStorage` — recarga sin perder la partida.
- Diseño responsive con estética de pergamino y oro, animaciones y confeti.

## Uso

No requiere build ni servidor. Abre `index.html` en cualquier navegador:

```bash
# desde la carpeta del proyecto
start index.html      # Windows
open index.html       # macOS
```

## Reglas de referencia

- [Scoring — UltraBoardGames](https://www.ultraboardgames.com/7wonders/scoring.php)
- [7 Wonders — Wikipedia](https://en.wikipedia.org/wiki/7_Wonders_(board_game))

---

Marcador no oficial, hecho por afición. *7 Wonders* es propiedad de Repos Production / Asmodee.
