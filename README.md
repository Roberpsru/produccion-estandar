# Calculadora de Producción Estándar · Ekoizpen Estandarraren Kalkulagailua

Herramienta web bilingüe (castellano / euskera) para estimar la **Producción Estándar (SOC)** de una explotación agraria a partir de los coeficientes oficiales por unidad física de 2023.

🔗 **[Abrir la calculadora](https://roberpsru.github.io/produccion-estandar/)** *(actualizar la URL con el nombre real del repositorio)*

---

## Qué calcula

La Producción Estándar es el **valor monetario de la producción bruta a precio de salida de explotación** (*farm gate price*). No es la facturación ni el valor de las ventas: incluye autoconsumo, consumo familiar, variaciones de existencias y productos secundarios; excluye pagos directos, IVA, subvenciones y compensaciones.

Se expresa como un coeficiente unitario (€/ha, €/cabeza, €/100 cabezas, €/colmena…) y se aplica a la cantidad física de cada cultivo o tipo de ganado.

## Cómo se usa

1. Selecciona el idioma (ES / EU) en la cabecera.
2. Pulsa **+ Añadir cultivo** o **+ Añadir ganado** según corresponda.
3. Por cada línea: elige el **grupo**, luego la **descripción** concreta, e introduce la **cantidad** (hectáreas, cabezas o colmenas según el tipo).
4. Los subtotales por sección y el total de la explotación se actualizan al instante.
5. **Imprimir / Exportar PDF** genera un resumen en una sola página A4 con los logos institucionales.

Todo el cálculo se realiza localmente en el navegador; no se envía ningún dato a ningún servidor.

## Detalles técnicos

- Archivo único HTML autocontenido (~256 KB). Datos, logos, lógica y traducciones embebidos.
- Sin dependencias salvo Google Fonts (Fraunces, Instrument Sans, IBM Plex Mono); funciona sin internet con tipografías del sistema.
- Sin frameworks, sin build, sin servidor.
- Compatible con navegadores modernos (Chrome / Edge / Firefox / Safari) en escritorio y móvil.
- 96 coeficientes oficiales de Producción Estándar, agrupados en cultivos y prados (con Hectárea o Área como unidad) y ganadería + colmenas (Cabeza, 100 cabezas o Colmena).

## Origen de los datos

Coeficientes oficiales de Producción Estándar (SOC) por unidad física de 2023.

## Créditos

Desarrollado para **Hazi** · Gobierno Vasco / Eusko Jaurlaritza.

## Licencia

Uso institucional. Consultar con los responsables del proyecto antes de redistribuir o adaptar.
