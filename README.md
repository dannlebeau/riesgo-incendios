# Riesgo de Incendio

Herramienta de análisis de riesgo de incendio para cualquier comuna de Chile, con dos modos de trabajo: **forestal** y **urbano**. Todos los datos se obtienen en tiempo real desde OpenStreetMap vía Overpass API.

---

## Modos de análisis

### 🌲 Forestal

Visualiza la cobertura vegetal dentro del límite comunal y clasifica cada polígono por nivel de riesgo de combustibilidad:

| Tipo | Tag OSM | Riesgo | Descripción |
|------|---------|--------|-------------|
| Plantación forestal | `landuse=forest` | Muy alto | Pino/eucalipto: alta carga combustible, propagación rápida |
| Bosque nativo | `natural=wood` | Alto | Mayor humedad, pero difícil acceso para combate |
| Matorral | `natural=scrub` | Medio | Combustión intensa en períodos secos |
| Brezal / pradera | `natural=heath` | Medio | Propagación rápida en viento |
| Pastizal | `natural=grassland` | Bajo | Riesgo estacional, seco en verano |
| Área verde | `landuse=grass` | Bajo | Mantenimiento reduce riesgo |
| Viñedo | `landuse=vineyard` | Medio | Varía según estado del cultivo |
| Huerto | `landuse=orchard` | Bajo | Irrigación frecuente reduce riesgo |

Muestra los **cuarteles de bomberos** del área con tres radios de cobertura: 5 km, 10 km y 15 km (límite operativo aproximado para incendio forestal).

### 🏘️ Urbano

Analiza la vulnerabilidad urbana ante incendios con tres capas de datos:

**Hidrantes (`emergency=fire_hydrant`)**
- Marcadores individuales en el mapa
- Círculo de cobertura de 150 m por unidad
- Conteo total y densidad visual

**Accesibilidad de calles**

| Nivel | Tipos de vía | Color | Descripción |
|-------|-------------|-------|-------------|
| Acceso amplio | primary / secondary / tertiary | Verde | Libre paso para carros bomba |
| Acceso medio | residential / unclassified | Naranja | Paso con precaución |
| Acceso estrecho | service / track | Rojo | Riesgo alto si hay autos estacionados |
| Sin acceso vehicular | path / footway / pasaje peatonal | Rojo oscuro | Inaccesible para carros bomba |

La clasificación usa el tipo de vía OSM como proxy del ancho real. Cuando la calle tiene el tag `width`, se muestra en el tooltip.

**Cuarteles de bomberos**
- Marcadores en mapa
- Tres radios de respuesta urbana: 1 km (~2 min), 3 km (~5 min), 5 km (~8 min)

---

## Fuentes de datos

| Dato | Fuente | Consulta |
|------|--------|----------|
| Vegetación y uso de suelo | OpenStreetMap | Overpass area (límite comunal exacto) |
| Hidrantes | OpenStreetMap | Overpass area |
| Calles | OpenStreetMap | Overpass area |
| Cuarteles de bomberos | OpenStreetMap | Overpass bbox (con margen) |
| Límite administrativo | OpenStreetMap admin_level=8 | Overpass area filter |
| Geocodificación | Nominatim | API REST |

---

## Jerarquía administrativa

Incluye 16 regiones, ~56 provincias y ~346 comunas de Chile (datos en `data/chile.json`).

---

## Tecnologías

| Herramienta | Uso |
|-------------|-----|
| [Leaflet.js](https://leafletjs.com) v1.9.4 | Mapa, panes z-order, marcadores |
| [Turf.js](https://turfjs.org) v6 | Análisis geoespacial (disponible para extensiones) |
| [Overpass API](https://overpass-api.de) | Todos los datos geográficos |
| [Nominatim](https://nominatim.openstreetmap.org) | Geocodificación de comunas |
| HTML + CSS + JS vanilla | Sin frameworks, sin build tools |

---

## Despliegue

Proyecto completamente estático, sin backend ni API keys.

```bash
# GitHub Pages, Netlify Drop, Vercel — cualquier hosting estático
vercel --prod
```
