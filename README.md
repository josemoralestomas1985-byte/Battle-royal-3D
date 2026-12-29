# 🏆 Último en pie 3D

Battle Royale 3D en tercera persona para jugar en el móvil, en horizontal, sin instalar nada desde el navegador o como app instalable (PWA).

## Cómo se juega

1. El avión cruza el mapa: pulsa **SALTAR** cuando quieras y dirige la caída con el joystick.
2. Al aterrizar, busca botín: armas, botiquines, munición y chaleco.
3. Sobrevive a los 19 rivales de la máquina y mantente dentro de la zona, que se cierra en 7 fases con pared azul visible.
4. Gana el último en pie. Tu mejor puesto, bajas y victorias quedan guardados en el móvil.

## Controles

- **Joystick izquierdo:** moverte.
- **Arrastrar en la parte derecha de la pantalla:** girar la cámara y apuntar.
- **DISPARO:** disparar (mantén para el rifle; toca a cada tiro con pistola, escopeta y francotirador).
- **COGER:** recoger el botín cercano. **CURAR:** usar un botiquín.
- En ordenador: WASD, arrastrar con el ratón, espacio para disparar, E coger, H curar.

## Armas

- **Pistola:** tiro a tiro, equilibrada. Empiezas con ella.
- **Escopeta:** 6 perdigones, devastadora de cerca.
- **Rifle:** automático, bueno a media distancia.
- **Francotirador:** tiro a tiro, daño enorme y mucho alcance.

## Técnica y límites honestos

- Un solo `index.html` con Three.js desde CDN (única dependencia externa): la primera vez necesita conexión para cargar el motor 3D; después queda en caché.
- Ligero a propósito para móviles sencillos: pocos polígonos, sin texturas pesadas, niebla que limita la distancia de dibujo, sombras simples bajo los personajes y resolución limitada.
- Los rivales son de la máquina: no hay juego en línea contra personas reales.
- Si un móvil muy justo va lento, cierra otras apps y juega en horizontal con el brillo moderado.

## Autoría

Juego original de Jose Antonio Morales Tomás.
Jose Antonio Morales Tomás. Todos los derechos reservados.
