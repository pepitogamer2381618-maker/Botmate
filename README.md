# BotMate Addon (prototipo inicial)

Proyecto fuente para Minecraft Bedrock en Android. Incluye un Behavior Pack y un Resource Pack separados, listos para importar como packs y probar.

## Qué incluye ahora
- Entidad `botmate:botmate`.
- Nombre visible BotMate y huevo de aparición.
- Comportamiento básico de compañero: mira al jugador, puede ser domesticado con manzanas y sigue a su dueño.
- Modelo humanoide y textura pixel-art inicial.

## Importante
Este es un **prototipo inicial**, no una IA completa. Todavía no implementa conversación libre por chat, recolección de objetos ni construcción automática. La compatibilidad exacta debe probarse en tu instalación de Bedrock 1.26.60.4; si el juego marca un error, comparte el contenido del registro y lo corregimos.

## Probar en Android
1. Descarga/clona este repositorio.
2. Entra en `behavior_packs/BotMate_BP` y comprime su contenido (incluido `manifest.json`) como un `.mcpack`.
3. Repite con `resource_packs/BotMate_RP`.
4. Renombra cada `.zip` a `.mcpack` y ábrelos con Minecraft. (No comprimas la carpeta contenedora: `manifest.json` debe quedar en la raíz del paquete).
5. En la configuración del mundo activa ambos packs.
6. En el chat ejecuta: `/summon botmate:botmate`.

## Estructura
- `behavior_packs/BotMate_BP`: entidad y comportamiento.
- `resource_packs/BotMate_RP`: apariencia y textos.
