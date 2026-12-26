# Datasets — Módulo 2 (Fundamentos de ML), edición 2027

Datos que se abren en los flujos de Orange (`flujos/NN-*.ows`) de cada clase o que usan sus slides.
Los de un taller se descargan desde la tabla de recursos de la edición; los datasets que trae Orange
(como Titanic, en la Clase 01) no se guardan aquí. **Todos los datos son sintéticos (generados para el curso) o de uso
público.** No se incluyen datos personales, reservados ni de marca.

## Convención de procedencia

Toda fila **Sintético** declara que la generó el docente —su script generador `.py` vive solo en el
repo privado y no se enlaza, porque Quarto publicaría el archivo enlazado—, que no representa a una
organización real y su licencia como **No declarada** cuando el titular no haya publicado una. Esa procedencia se replica visiblemente en los materiales que usen el dataset.

| Archivo | Origen | Descripción | Usado en |
|---|---|---|---|
| `compras_en_linea.csv` | C. Sakar e Y. Kastro · [UCI #468](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) · CC BY 4.0 | 12.330 visitas a una tienda en línea durante un año (cada una de un usuario distinto) × 14 columnas; target `compro` (sí/no, 15,5 % sí). Columnas y categorías en español, tiempos en minutos, tasas en %, sin las cuatro columnas de códigos anonimizados. Versión para Orange de `compras_en_linea.parquet` (2026). | Clase 01 (caso de las slides; no se publica para descargar) |
| `precios_casas_rm.csv` | **Compilación propia** — Sebastián Contreras, mediante *web scraping* de avisos de [Enlace Inmobiliario](https://www.enlaceinmobiliario.cl/) y [GoPlaceIt](https://www.goplaceit.com/) · licencia no declarada | 2.377 casas en venta de la Región Metropolitana × 15 columnas; target `precio_uf`. Al cargarlo con File, Orange deja 14 columnas como variables y `estacion_cercana` como texto en meta, sin target. Modificaciones respecto de los avisos: columnas estandarizadas, codificación UTF-8 y faltantes agregados en 2026 con fines didácticos en `area_construida` (142) y `estacionamiento` (118), sin un mecanismo de ausencia real. 220 filas repiten otra (la misma casa publicada más de una vez) y se conservan a propósito: en el taller, Unique deja 2.158 casas (no 2.157, porque una de las copias tiene un vacío y Unique no considera iguales dos vacíos). Copia idéntica de la de 2026 (SHA-256 `265fb1ef1bf4f150e5e7aa4ef1c6faf615663986b352d05564c7480c22e734d0`), sin identificadores personales. Se guarda aquí porque `make check` lo exige al consolidar; el taller y la demo de marimo lo cargan desde su [URL pública de 2026](https://raw.githubusercontent.com/sebastiancontz/ust-fundamentos-machine-learning-colab/main/ediciones/2026/datasets/precios_casas_rm.csv). | Clase 02 (taller, slides y demo de marimo del docente) y Clase 03 (regresión) |