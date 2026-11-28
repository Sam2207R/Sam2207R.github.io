# ¡Pedido Listo! *(Order Up!)*

[🇵🇪 Español](README.md) · 🇬🇧 English

**A practice slot game themed around a Peruvian restaurant kitchen.**
Concept, UX/UI design and development: **[Sam2207R](https://github.com/Sam2207R)** · © 2026

▶️ **Play:** https://sam2207r.github.io/pedido-listo/

> Practice game with play-money credits. No real money is wagered or paid out. The in-game interface is in Spanish.

<p align="center"><a href="https://sam2207r.github.io/pedido-listo/"><img src="captura.jpg" alt="Screenshot of ¡Pedido Listo!: ceviche, pachamanca and arroz chaufa order tickets above a grid of 3D Peruvian ingredients" width="480"></a></p>

## The concept

Most slot games treat their theme as decoration. In **¡Pedido Listo!** the theme drives the mechanics: the player works a Peruvian kitchen at rush hour and, on top of regular wins, has **order tickets** to fill before time runs out. Chance becomes a goal with visible progress.

## Mechanics

- **Pay-anywhere with cascades:** 8 or more matching ingredients anywhere on a 6×5 grid.
- **Order tickets:** 3 active orders (ceviche, lomo saltado, causa, pachamanca, chaufa, sudado, seafood rice). Every collected ingredient fills its bar. Complete an order to get paid; after 12 spins the customer walks out.
- **Flaming pan:** burns one ingredient type off the board and sends it straight to the orders.
- **Clumsy helper:** drops a tray and fills one column with a single ingredient.
- **Rush hour:** free spins where combos, ingredients and dishes count double.
- **Banquet:** a hold & win bonus where you fill the table, with MINI, MINOR, MAJOR and GRAND jackpots.

## Math

Tuned with a simulation of 800,000 spins:

| Metric | Value |
|---|---|
| Theoretical RTP | ~96% |
| Winning spins | ~39% |
| Order completed | ~1 every 17 spins |
| Rush hour | ~1 in 440 spins |
| Banquet | ~1 in 660 spins |

The game shows the player's **session RTP** on screen, so they can watch the result converge toward the theoretical value as the number of spins grows.

## Technology

A single HTML file with no dependencies: vector SVG graphics with depth, 3D CSS animations, and music and sound effects generated in real time with the Web Audio API (an Afro-Peruvian *festejo* rhythm in 12/8).

## License

© 2026 Sam2207R. All rights reserved. See [LICENSE](LICENSE).
