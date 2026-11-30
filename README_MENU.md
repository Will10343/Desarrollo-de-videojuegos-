# Menú del juego

## Qué se agregó
- `Assets/Scenes/MainMenu.unity` (se genera solo la primera vez que abres el proyecto; también desde
  **Tools ▸ Menú ▸ Construir escena MainMenu**). Queda como escena 0 en Build Settings.
- Menú principal: splash "PRESIONA CUALQUIER TECLA" → JUGAR / NIVELES / CONTROLES / SALIR.
  Fondo con el arte de la sala de máquinas (drift lento), engranajes girando, polvo de píxeles,
  scanlines, viñeta, Alex animado (idle) y título con glitch RGB. Navegación con mouse, teclado y gamepad.
- Menú dentro de los niveles (se inyecta solo, sin tocar las escenas): **ESC / P / Start** pausa
  (REANUDAR, REINICIAR NIVEL, MENÚ PRINCIPAL); pantalla de **HAS CAÍDO** al morir; pantalla de
  **NIVEL COMPLETADO** al terminar (LevelObjective, jefe derrotado o todas las válvulas destruidas) con
  botón SIGUIENTE NIVEL.
- Transición con fundido a negro entre escenas y sonidos 8‑bit generados por código (sin archivos de audio).
- Fuente pixel **Press Start 2P** (licencia OFL) en `Assets/Resources/Fonts`.

## Dónde tocar
- Título / subtítulo / nombres de nivel: `Assets/Editor/Menu/MainMenuSceneBuilder.cs` (`GameTitle`,
  `GameSubtitle`) y `Assets/Scripts/UI/Menu/SceneFlow.cs` (`LevelTitles`). Luego reconstruye la escena
  desde el menú Tools (o edita la escena directo en el editor).
- Colores: `Assets/Scripts/UI/Menu/MenuTheme.cs`.
- Volumen de los sonidos: `UiSfx.Volume`.
- Si no quieres que un nivel termine al destruir todas las válvulas: `InGameMenu.AutoCompleteWhenAllValvesDestroyed = false`.

## Ejecutar
Abre el proyecto con Unity 6000.6.x desde Unity Hub, abre `Assets/Scenes/MainMenu.unity` y dale Play.

## Android (APK)
- `Builds/Android/ALEX.apk` (IL2CPP, ARM64 + ARMv7, Android 8.0+, firma debug para instalar por APK).
- En móvil aparecen controles táctiles automáticamente: joystick a la izquierda, botones
  SALTAR / E / CORRER a la derecha y pausa arriba a la derecha (`Assets/Scripts/UI/Menu/TouchControls.cs`).
  Para probarlos en el editor: `TouchControls.ForceEnable = true`.
- Regenerar APK: **Tools ▸ Menú ▸ Construir APK (Android)** (requiere el módulo Android Build Support).

## Mapa del mundo (hub) — "Entre dos mundos"

`JUGAR` ya no abre el Nivel 1 directamente: carga `Assets/Scenes/WorldMap.unity`, el mapa de la ciudad
(`mapa.jpeg` del GDD) construido **tile por tile** con Tilemaps. Alex camina por el mapa y entra a cada
mazmorra por un portal.

- **Arte**: `Assets/Art/WorldMap/mapa.png` (1696×928, "Pixel-Art Town Divided by River and Gate") cortado en 53×29 tiles de 32 px
  (1 tile = 1 unidad). Los tiles viven como sub-assets en `Assets/Art/WorldMap/WorldMapTiles.asset`.
- **Colisión**: `Assets/Art/WorldMap/walkmap.txt`, grilla de 212×116 celdas de 8 px sacada de los colores del mapa (solo son
  transitables los caminos de tierra y las calles de adoquín, más los accesos a fábrica, centro de mando y torre). El builder fusiona las celdas bloqueadas en
  `BoxCollider2D`s (objeto `WorldColliders`).
  `#` bloqueado, `.` libre, `1` puerta del muro, `2` reja de la torre, `S` spawn, `A`/`B`/`C` portales de los niveles 1/2/3.
  Edita el texto y vuelve a construir la escena: **Tools ▸ Menú ▸ Construir mapa del mundo (WorldMap)**.
  Para ver las celdas bloqueadas en el editor activa el `TilemapRenderer` de `CollisionGrid/Collision`.
- **Portales** (`WorldPortal` + `PortalFx`): A = fábrica del Sifón (Nivel 1), B = centro de mando (Nivel 2),
  C = torre del Arquitecto (Nivel 3). Cian = disponible, rojo = bloqueado, dorado = completado. Se entra con **E**
  (botón E en móvil).
- **Muro** (`WorldGate`): la puerta norte se derrumba al completar el Nivel 1 y la central al completar el Nivel 2
  (según el GDD, cada jefe agrieta el muro).
- **Progreso** (`GameProgress`): se guarda en PlayerPrefs. Al completar un nivel aparece `VOLVER AL MAPA`
  (también en pausa y game over) y Alex reaparece junto al portal.
- **Cheats del GDD** en el mapa: `F2` completar siguiente nivel, `F6` teletransporte al siguiente portal,
  `F8` volver al spawn, `F9` borrar progreso.
- **Para probar rápido**: **Tools ▸ Menú ▸ Jugar mapa del mundo**.

## Guía de niveles (`LevelGuide`)

Se inyecta sola en Level1/2/3 (`Assets/Scripts/World/LevelGuide.cs`): tarjeta de misión al empezar (juego congelado hasta
pulsar una tecla / tocar), línea de objetivo arriba, contador de pulsaciones de la válvula, medidor de **INUNDACIÓN**
(Nivel 1; si llega al 100 % con la válvula abierta → *game over*), flecha que bota sobre el objetivo y aviso
`PULSA E` al estar en rango. Los textos de cada nivel están en `LevelGuide.Configs`.

## Capa de acción (combate, monedas, tienda) — `Assets/Scripts/Gameplay`

Se inyecta sola en el mapa y en los niveles (`GameplayBootstrap`), sin editar escenas.

- **Flujo**: JUGAR → mapa. La **puerta del muro está cerrada** hasta completar el Nivel 1. Al completar un nivel
  solo aparece **CONTINUAR** → vuelves al **mapa** (junto a la puerta del nivel), la cámara viaja a la puerta y la ves
  derrumbarse. El siguiente nivel se alcanza caminando por el muro abierto.
- **Espada** (`PlayerCombat`): CLIC izquierdo o J/K (gamepad X, botón ESPADA en móvil). **H** usa un botiquín.
  **ESPACIO** salta y esquiva las embestidas.
- **Saqueadores rojos** (`RedImp`): hombrecitos rojos que patrullan las calles, ven a Alex ("!"), lo persiguen por las
  calles (`NavGrid`), embisten y quitan 1 corazón. Normal = 2 golpes, **bruto** (más grande) = 5. Sueltan monedas.
  Hay un grupo vigilando la puerta del muro y más del lado rico. Posiciones en `WorldEncounters.Enemies`.
- **Monedas** (`Coin`, `PlayerInventory`): en las calles (se recogen una sola vez), de enemigos y cajas. +15/+30/+45
  la primera vez que completas cada nivel. Se guardan en PlayerPrefs.
- **Tienda** (`ShopStall`): "Chatarrería de Don Tito", junto al inicio. E para abrir. Herramientas: Botiquín (8),
  Espada de acero (30, doble daño), Chaleco de chatarra (40, +1 corazón), Imán (15, atrae monedas).
- **Alex mira hacia donde lo giraste** al quedarse quieto (`MovimientoJugador.LateUpdate`).
- **Nivel 1 más dinámico** (`Level1Dynamics`): 3 oleadas de saqueadores; la válvula está **atascada** mientras queden
  enemigos; cada giro (E) trae la siguiente oleada. Rejillas de vapor (parpadean rojo 1,5 s antes), cajas de
  herramientas rompibles (corazón o monedas), monedas, y cada saqueador derrotado baja el agua.
- **Trucos** en el mapa: `F5` +100 monedas, `F9` borra progreso **e** inventario.
