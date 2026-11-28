# ¡Pedido Listo!

🇵🇪 Español · [🇬🇧 English](README.en.md)

**Tragamonedas de práctica con temática de cocina peruana.**
Concepto, diseño UX/UI y desarrollo: **[Sam2207R](https://github.com/Sam2207R)** · © 2026

▶️ **Jugar:** https://sam2207r.github.io/pedido-listo/

> Juego de práctica con créditos ficticios. No usa dinero real ni entrega premios.

<p align="center"><a href="https://sam2207r.github.io/pedido-listo/"><img src="captura.jpg" alt="Captura de ¡Pedido Listo!: comandas de ceviche, pachamanca y arroz chaufa sobre una cuadrícula de ingredientes peruanos en 3D" width="480"></a></p>

## El concepto

La mayoría de tragamonedas usan el tema solo como decoración. En **¡Pedido Listo!** el tema define la mecánica: el jugador trabaja en una cocina peruana en hora punta y, además de los premios por combinación, tiene **comandas** que completar contra el reloj. Así el azar se convierte en un objetivo con progreso visible.

## Mecánicas

- **Paga en cualquier lugar con cascadas:** 8 o más ingredientes iguales en una cuadrícula de 6×5.
- **Comandas:** 3 pedidos activos (ceviche, lomo saltado, causa, pachamanca, chaufa, sudado, arroz con mariscos). Cada ingrediente recogido llena su barra; si completas una comanda la cobras, y si pasan 12 giros el cliente se va.
- **Sartén en llamas:** quema un tipo de ingrediente y lo envía a las comandas.
- **Ayudante torpe:** llena una columna con un solo ingrediente.
- **¡Hora punta!:** giros gratis con combos, ingredientes y platos x2.
- **Banquete:** bono Hold & Win de llenar la mesa, con jackpots MINI, MINOR, MAJOR y GRAND.

## Matemática

Calibrado con una simulación de 800.000 giros:

| Métrica | Valor |
|---|---|
| RTP teórico | ~96% |
| Giros con premio | ~39% |
| Comanda completada | ~1 cada 17 giros |
| Hora punta | ~1 de cada 440 giros |
| Banquete | ~1 de cada 660 giros |

El juego muestra en pantalla el **RTP de la sesión** para que el jugador vea cómo el resultado se acerca al teórico a medida que aumentan los giros.

## Tecnología

Un solo archivo HTML, sin dependencias: gráficos SVG vectoriales con volumen, animaciones CSS 3D, y música y efectos generados en tiempo real con Web Audio API (ritmo de festejo afroperuano en 12/8).

## Licencia

© 2026 Sam2207R. Todos los derechos reservados. Ver [LICENSE](LICENSE).
