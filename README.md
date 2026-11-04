# Conciliador de ventas | Fudo

Herramienta web para el equipo de Customer Success de Fudo Argentina. Explica las diferencias que ven los clientes entre ventas, cobros, facturación y ARCA.

## Pestañas

**Ventas vs ingresos.** Se sube la exportación completa del reporte de ventas de Fudo (.xls o .xlsx). Concilia productos, descuentos, ventas, medios de pago, propinas y comprobantes fiscales, y arma un texto para enviarle al cliente.

**Fudo vs ARCA.** Se sube el reporte de ventas de Fudo y el archivo de Mis Comprobantes Emitidos de ARCA (.xlsx o .csv). Cruza comprobante por comprobante y detecta faltantes, diferencias de importe, comprobantes de otro período y saltos de numeración.

## Privacidad

Todo se procesa en el navegador. Los archivos de los clientes no se suben a ningún servidor, ni siquiera a GitHub.

## Publicación

El sitio es un único archivo `index.html`, publicado con GitHub Pages desde la rama `main`. Para actualizarlo, reemplazá `index.html` y hacé commit.

Dependencias externas (por CDN): SheetJS 0.18.5 para leer Excel y las tipografías Barlow e IBM Plex Mono de Google Fonts.
