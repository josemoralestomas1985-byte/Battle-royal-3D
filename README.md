# 🏆 Último en pie 3D

Battle Royale 3D en tercera persona para jugar en el móvil, en horizontal, sin instalar nada desde el navegador o como app instalable (PWA).

## Cómo se juega

1. El avión cruza el mapa: pulsa **SALTAR** cuando quieras, mira cómo se aleja, cae en caída libre hasta que se abre el paracaídas y dirige el descenso con el joystick viendo el pueblo desde arriba.
2. Al aterrizar, busca botín: armas, botiquines, munición, chaleco y piezas 🔧.
3. Sobrevive a los 19 rivales de la máquina y mantente dentro de la zona, que se cierra en 7 fases con pared azul visible.
4. Gana el último en pie. Tu mejor puesto, bajas y victorias quedan guardados en el móvil.

## Controles

- **Joystick izquierdo:** andar a ritmo normal; solo **esprintas** si lo adelantas a fondo del todo. En ordenador, Mayúsculas para esprintar.
- **Arrastrar en la parte derecha de la pantalla:** girar la cámara y mirar mucho más arriba y más abajo.
- **🎯 APUNTAR (mantener):** como en Call of Duty, pasas a mirar en primera persona por la mira de tu arma, con zoom y mucha más precisión según el arma y su rareza —el francotirador trae visor con retícula, el rifle mira de 2x, la ballesta mira telescópica—; apuntando te mueves más lento y al soltar vuelves a tercera persona. En ordenador, mantén la tecla C.
- **DISPARO:** disparar (mantén para el rifle; toca a cada tiro con pistola, escopeta y francotirador).
- **COGER:** recoger el botín cercano. **CURAR:** usar un botiquín.
- **⇄ CAMBIAR:** rotar entre las armas de tu mochila. **🎒 MOCHILA:** ver tus armas, elegir la de en mano y usar piezas.
- **⚒️ FUSIONAR:** aparece cuando llevas dos armas iguales; fúndelas en la rareza siguiente.
- **⛶ PANTALLA COMPLETA:** al pulsar **JUGAR** el juego pide pantalla completa y horizontal; con este botón, visible en el menú y durante la partida, puedes entrar o salir cuando quieras. Si Chrome no lo permite, instálalo como app: Chrome > tres puntos ⋮ > **Instalar y crear acceso directo**, y abrirá a pantalla completa siempre.
- En ordenador: WASD, arrastrar con el ratón (o flechas arriba/abajo para mirar), espacio para disparar, C mantener para apuntar por la mira, E coger, H curar, Q cambiar, F fusionar, I mochila, 1-6 elegir arma.

## Armas, rarezas y fusión

Hay **9 armas**, cada una con su cadencia, cargador, recarga, daño, alcance y sonido:

- **Pistola:** tiro a tiro, equilibrada. Empiezas con ella.
- **Revólver:** tiro a tiro, daño alto, cargador de 6 y recarga lenta.
- **Escopeta:** 6 perdigones, devastadora de cerca.
- **Subfusil:** automático muy rápido, ideal de cerca.
- **Rifle:** automático, bueno a media distancia.
- **Rifle de ráfaga:** ráfagas de 3 tiros precisos con pausa.
- **Ametralladora ligera:** automática y dispersa, cargador de 75, recarga muy lenta.
- **Francotirador:** tiro a tiro, daño enorme y mucho alcance.
- **Ballesta:** silenciosa, daño altísimo, un solo virote por recarga.

Cada arma aparece con una **rareza** —básica (blanco), especial (verde), rara (azul), legendaria (morado) o perfecta (dorado)— visible en el color de su haz de luz en el suelo, y con **mejoras aleatorias** de daño, velocidad de disparo, velocidad de recarga y tamaño de cargador (de 1 a 3 según la rareza). A más rareza, más daño, más cargador y recarga más rápida.

**Fusión:** si llevas **dos armas del mismo tipo y la misma rareza**, aparece el botón **⚒️ FUSIONAR** y se funden en una de la rareza siguiente: 2 básicas → especial → rara → legendaria → **perfecta**, que es el tope y brilla en dorado. Al fusionar se conserva lo mejor de ambas armas y puede ganar una mejora nueva. Tu mochila guarda hasta **6 armas**.

**Piezas 🔧:** se encuentran en el botín y, desde la mochila, cada una mejora un atributo concreto del arma que llevas en mano. Los rivales también recogen armas de rarezas variadas y fusionan las suyas.

## Técnica y límites honestos

- Un solo `index.html` con Three.js desde CDN (única dependencia externa): la primera vez necesita conexión para cargar el motor 3D; después queda en caché.
- Ligero a propósito para móviles sencillos: pocos polígonos, geometría instanciada, niebla que limita la distancia de dibujo, sombras simples bajo los personajes y resolución limitada. Cielo con degradado y sol, casas con tejado, chimenea y porche, árboles de dos copas, partículas de viento en la caída e impactos con polvo y fogonazo.
- Los rivales son de la máquina: no hay juego en línea contra personas reales.
- Si un móvil muy justo va lento, cierra otras apps y juega en horizontal con el brillo moderado.

## Autoría

Juego original de Jose Antonio Morales Tomás.
Jose Antonio Morales Tomás. Todos los derechos reservados.
