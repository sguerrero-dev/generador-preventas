# Generador de preventas solares

Aplicación web estática (un solo `index.html`) que arma la preventa de un sistema solar fotovoltaico paso a paso, con la misma lógica de las hojas de análisis económico: Datos 2, Cálculos, Área, Capex, Producción, Liquidación y Curva diaria.

## Publicar en GitHub Pages
1. Sube esta carpeta a un repositorio (`index.html`, `data/`).
2. En el repositorio: **Settings → Pages → Build and deployment → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La app queda en `https://<usuario>.github.io/<repositorio>/`.

## Datos que se actualizan
- `data/tarifas.json`: tarifas por operador de red (Air-e, Afinia, Vatia, EPM…), nivel, propiedad y mes. Actualízalo cada mes. Desde la app (paso 2, *Editar tabla de tarifas*) puedes agregar meses y copiar el JSON listo para pegar aquí.
- `data/catalogo.json`: paneles, inversores, baterías (precios de costo) y proyectos de referencia para comparar el $/Wp.
- Para leer las tarifas desde Azure (Blob Storage o una Function), pon la URL del JSON en el paso 2. El servidor debe permitir CORS desde `https://<usuario>.github.io`.

## Conexiones
- **NASA POWER**: el paso 4 consulta las horas sol pico mensuales (`ALLSKY_SFC_SW_DWN`, climatología) con la latitud y longitud del proyecto.
- Las preventas se guardan en el navegador (localStorage). Exporta el `.json` para compartirlas o moverlas de equipo.
- *Descargar Excel* genera un libro con Resumen, Consumos, Cálculos, Capex, Producción, Liquidación y Flujo.
