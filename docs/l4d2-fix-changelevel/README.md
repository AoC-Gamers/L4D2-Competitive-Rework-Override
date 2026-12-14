# Fix Changelevel

La versión 1.3.1 sustituye el binario de SirPlease en
`addons/sourcemod/plugins/fixes/l4d2_fix_changelevel.smx`. Conserva la lógica
de transición de la versión 1.3. El servidor debe proporcionar Left4DHooks,
SDKTools, DHooks y `addons/sourcemod/gamedata/l4d2_fix_changelevel.txt`
de la distribución base. Mantén una sola copia cargada mediante `generalfixes.cfg`.

El plugin registra `l4d2_fix_changelevel` en `AskPluginLoad2`. Los consumidores
consultan `LibraryExists` en `OnAllPluginsLoaded` y actualizan el estado con
`OnLibraryAdded` y `OnLibraryRemoved`. La biblioteca sirve para detectar el
proveedor y no exporta natives. Es distinta de `l4d2_changelevel` de LuxLuma.

Cuando está disponible, usa `ForceChangeLevel` para pasar por la función que
intercepta el fix. El comando de consola `changelevel` omite esa intercepción.
La presencia de la biblioteca por sí sola no verifica el estado del Director.
