# Control de Recepción — QA Dep (Grupo Latyn)

App web móvil/escritorio para controlar etiquetas recibidas (**Unitaria EAN-13**, **Inner bag ITF-14** y **Master box ITF-14**) contra el maestro embebido (**2.498 artículos, fecha base 29/12/2026**).

## Acceso en línea (GitHub Pages)
https://mbluis4.github.io/control-de-recepcion/

## Funcionalidades principales
- Escaneo en vivo de códigos de barras EAN-13 e ITF-14 con cámara trasera (enfoque automático, linterna, zoom y lectura automática), más respaldo por foto o ingreso manual.
- Validación de cantidad y texto (**Coincide / No coincide**), detección de códigos duplicados en el maestro, prevención de lecturas duplicadas y soporte para filas **Sin artículo**.
- Campos de cabecera **OCE / proveedor**, **Responsable (Controló)**, **Fecha** y opción **Este control no lleva etiqueta unitaria**.
- Edición de cantidades Inner / Master solo para el control en curso y observaciones por etiqueta y generales.
- Carga de hasta **2 fotos por artículo** (guardadas en IndexedDB a 1200 px).
- Exportación a **PDF compacto A4** (`Control_de_recepcion_<OCE>_<fecha>.pdf`) y **Collage de fotos** (4 por hoja A4 a 900 × 1200 px).
- Gestión e importación offline del maestro en formato **Excel (.xlsx)**, **CSV** o **JSON**.
