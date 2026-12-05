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
