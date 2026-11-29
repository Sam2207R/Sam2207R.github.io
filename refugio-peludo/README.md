# Refugio Peludo

🇵🇪 Español · [🇬🇧 English](README.en.md)

**Juego de gestión con fin social sobre perros y gatos de refugio.**
Concepto, diseño UX/UI y desarrollo: **[Sam2207R](https://github.com/Sam2207R)** · © 2026

▶️ **Jugar:** https://sam2207r.github.io/refugio-peludo/

<p align="center"><a href="https://sam2207r.github.io/refugio-peludo/"><img src="captura.jpg" alt="Captura de Refugio Peludo: mapa isométrico del refugio con perros y gatos en sus camitas, nubes de necesidad, comedor, spa, consultorio y patio" width="600"></a></p>

## El concepto

Rosa abrió un pequeño refugio y necesita ayuda. El jugador cuida a perros y gatos rescatados hasta que estén sanos y felices, y luego elige la familia adecuada para cada uno. Es un juego rápido y emotivo, pero con un objetivo real: **enseñar a reconocer lo que necesita una mascota y promover la adopción responsable**.

## Mecánicas

- **¿Qué le pasa?** Cada peludo muestra una señal ("Tiembla escondido en un rincón", "Se rasca sin parar") y el jugador elige el cuidado correcto: comida, baño, juego, veterinario o cariño.
- **Señales de la vida real:** cada señal aprendida explica qué puede significar en una mascota de verdad y cuándo ir al veterinario. Se guardan en una guía de 15 señales.
- **Historias con pista:** la historia de cada peludo anticipa su primera necesidad o su hogar ideal.
- **Adopción responsable:** familias diversas (dos mamás, dos papás, mamá o papá solteros, abuelos que crían a sus nietos, amigas que viven juntas…), cada una con su estilo de vida. Hay que elegir la que encaje con la personalidad del peludo y revisar antecedentes: algunas familias tienen reportes de descuido.
- **Confianza:** los peludos miedosos necesitan cariño y compañía antes de irse.
- **Personajes especiales:** Missy, Cooper y Don Lucho, con historias reales, y **tu propia mascota** diseñada en el creador.
- **Eventos sorpresa:** camada de gatitos, apagón, tormenta, inspección, feria de adopción masiva y más.
- **Modos:** historia de 5 días, modo sin fin y **desafío del día** de 90 segundos, igual para todos, con racha y resultado para compartir.
- **Progreso:** donaciones para mejorar el refugio, álbum de adoptados con el "antes y después", y el diario de Rosa.

## Decisiones de diseño

- **Feedback de ritmo:** contador visible, aviso de "¡Vas bien!" o "¡Apúrate!", combos y música adaptativa que se acelera cuando el refugio se llena.
- **Lectura rápida pero con sentido:** la pista es la protagonista y no se delata con íconos; la adopción se decide comparando etiquetas del hogar ideal.
- **Accesibilidad:** controles con teclado (1 a 5), etiquetas para lectores de pantalla y diseño adaptado a celular.
- **Inclusión:** familias de distintas composiciones, tonos de piel y edades. Los antecedentes negativos se asignan al azar, nunca según quién forma la familia.
- **Bilingüe:** español e inglés.

## Tecnología

Un solo archivo HTML, sin dependencias: ilustraciones SVG 2D generadas por código (cada peludo combina rasgos, colores y 5 expresiones), mapa isométrico, y música y efectos creados en tiempo real con Web Audio API.

## Licencia

© 2026 Sam2207R. Todos los derechos reservados. Ver [LICENSE](LICENSE).
