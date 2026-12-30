# Skills de Marketplace para artículos de hogar en Ecuador

Adaptación en español de [facebook-marketplace-skills](https://github.com/kevinbadi/facebook-marketplace-skills), de Kevin Bahrabadi,
que parte de [marketplace-skill](https://github.com/maverickmaltin/marketplace-skill), de Maverick Maltin.

| Original | Skill en este fork | Qué hace |
| --- | --- | --- |
| `mp-list`, `mp-price` | `anuncio-hogar-ecuador` | Escribe el anuncio y propone el precio con comparables **solo de Facebook Marketplace**, aportados por quien vende |
| `mp-photos` | `fotos-hogar-ecuador` | Prepara la mejora de luz y fondo **en ChatGPT** y compara el resultado con la foto real |
| `mp-bundle` | `combos-hogar-ecuador` | Agrupa artículos para el mismo comprador y calcula el precio sin bajar del mínimo |
| `mp-publish` | `publicar-hogar-ecuador` | Revisa el anuncio y deja cada campo listo; **la persona pulsa Publicar** |
| `mp-available` | `responder-compradores-ecuador` | Redacta respuestas, incluida "¿sigue disponible?", y avisa de estafas; **la persona las envía** |

La entrega es en un lugar público del sector Pinar Bajo, Quito.

Este fork reemplaza las 15 skills originales, incluidas las que publicaban y respondían solas. Siguen en el historial de Git.

## Instalar

En Claude Code:

```
/plugin marketplace add luciadavalos-b2bt/facebook-marketplace-skills
/plugin install marketplace-hogar-ecuador@marketplace-hogar-ecuador
```

Luego abre un chat nuevo, adjunta fotos de un artículo y escribe: "Quiero vender esto en Marketplace".

## Licencia

MIT. Se conservan los avisos de copyright originales en [LICENSE](LICENSE). Sin relación con Meta ni con OpenAI.
