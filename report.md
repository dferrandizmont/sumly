# Migración Ko-fi a Buy Me a Coffee — FASE 1

## Ficheros cambiados

- `README.md`: sustituido el badge Ko-fi por el badge BMC con el formato de referencia y el texto inglés `Buy_me_a_coffee`.
- `README.es.md`: sustituido el badge Ko-fi por el badge BMC con el formato de referencia y el texto español existente `Invítame a un café` (codificado en la URL de shields.io).
- Ambos badges enlazan a `https://buymeacoffee.com/danielmf.dev`. Se mantuvieron su posición y el orden del resto de badges.

## Coincidencias restantes

La búsqueda final `git grep -n -i -E 'ko[-_ ]?fi|ko--fi|danielmfdev'` no devolvió coincidencias. Por tanto, no quedan coincidencias que clasificar como FASE 2, LEGAL/HISTÓRICO, TERCERO o TEST NEGATIVO. La búsqueda de enlaces antiguos en los README y `docs/` tampoco devolvió resultados.

## Gemelo

No comparé el gemelo: trabajé únicamente en este worktree. Los ficheros cambiados aquí son `README.md` y `README.es.md`; las diferencias respecto al gemelo quedan sin verificar.

## Comprobaciones

- `git diff --check`: correcto, sin errores.
- `git diff --stat`: `README.es.md` y `README.md`, 2 inserciones y 2 eliminaciones. El informe nuevo no aparece en este resumen porque aún no está seguido por Git.
- Verificación de BMC: ambos README contienen el enlace exacto `https://buymeacoffee.com/danielmf.dev` y el badge con `logo=buymeacoffee`.
- `check_readme.py <repo>`: falló con 2 problemas preexistentes de estructura. Espera las secciones `Contributing` / `Contribuir`; el contenido actual en HEAD ya tenía `Feedback` / `Comentarios`. No se modificaron esos textos.
- No se ejecutaron tests, analyze ni builds; el cambio es de documentación.

## Dudas

La diferencia de secciones observada por `check_readme.py` queda pendiente de resolver por separado. El estado del gemelo no se verificó.
