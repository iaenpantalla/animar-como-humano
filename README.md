# Animar como humano

Una skill gratis para que Claude haga dibujos animados con peso: personajes que caminan, frenan, saltan, empujan y reaccionan.

![La misma escena sin las reglas y con las reglas](antes-y-despues.gif)

## [Descargar animar-como-humano.zip](../../raw/main/animar-como-humano.zip)

No lo descomprimas si vas a usarlo en la web o en la app de Claude.

## Instalar en Claude

1. En **Settings › Capabilities**, activa la creación de archivos y la ejecución de código.
2. Entra en [claude.ai/plugins](https://claude.ai/plugins) y pulsa **Agregar › Subir plugin** (en inglés, **Add › Upload plugin**).
3. Elige el ZIP y pulsa **Subir** (**Upload**).

Si tu menú todavía dice **Customize**: Customize › Skills › + › Create skill › Upload a skill.

**En Claude Code:** descomprime el ZIP y copia la carpeta `animar-como-humano` dentro de `~/.claude/skills/`.

## Tu primer pedido

> Usa la skill animar-como-humano. Haz un plano de 5 segundos: un gato camina, ve un pepino y salta del susto. Formato 9:16.

Primero Claude te enseña una tabla con lo que va a pasar. Si te gusta, dile que sí; si no, cámbiala. Después recibirás un archivo HTML. Ábrelo en Chrome o Edge: ahí puedes ver la animación, añadir tu voz y descargar el video.

## Qué trae

- Un motor de animación en 2D, sin dependencias.
- 30 reglas de movimiento, cámara, ritmo y sonido.
- Un revisor que dice en qué segundo está el fallo y cómo arreglarlo.
- Cuatro tipos de personaje, cinco fondos y una escena completa de ejemplo.

## Qué no hace

No hace 3D ni estilo realista, y no incluye voz ni música. Los personajes son para practicar: cámbialos para que tu canal tenga los suyos.

## Licencia

MIT. Puedes usarla, modificarla y ganar dinero con los videos que hagas.

Hecha por **IA en Pantalla**: [YouTube @iaenpantalla](https://www.youtube.com/@iaenpantalla). La idea de regalar una skill de animación se inspira en [este video de Travis_Ctrl_Z](https://www.youtube.com/watch?v=kkaSET4KSDk); el código, los personajes y los textos son propios.
