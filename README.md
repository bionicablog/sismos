# Suite Sísmica · Sismos registrados por zona

¿Ha habido algún terremoto cerca? Preparé esta web para que puedas buscar una zona y ver qué sismos se han registrado, de dónde salen los datos y qué periodo estás mirando.

Soy Julián Urrea. Hice esta web como proyecto personal para entender mejor los datos de sismos registrados. No soy especialista en sismología. Si quieres saber más sobre mí, puedes ver mi [CV](https://bionicablog.github.io/cv/). Para consultar información sísmica oficial y avisos, dejo enlazados el [Instituto Geográfico Nacional](https://www.ign.es/web/ign/portal/sis-catalogo-terremotos) y [Protección Civil](https://www.proteccioncivil.es/).

**Web:** https://bionicablog.github.io/sismos/

---

## Estructura

```
sismos/
├── index.html      # La web: HTML, CSS y JS
├── municipios.js   # Municipios de España, con sus coordenadas
├── LICENSE         # MIT, para el código
└── README.md
```

Sin dependencias que instalar, sin build, sin backend. Se abre y funciona.
Carga por CDN: Leaflet 1.9.4, Google Fonts (Barlow Condensed + IBM Plex Mono).

---

## Módulos

| Módulo | Qué vas a ver |
|---|---|
| **Qué ha pasado** | El sismo mayor, cuántos se han registrado y qué hacer si tiembla. |
| **Mapa y lista** | Dónde y cuándo ha sido cada sismo. |
| **Grupos** | Los sismos que han ocurrido cerca unos de otros, grupo por grupo. |
| **Ritmo y tamaño** | Cuántos ha habido al día y de qué magnitud. |
| **Comparar con grandes terremotos lejanos** | Si en una región se registraron más sismos tras un gran terremoto lejano que en fechas elegidas al azar. Está en el pie de la página. |

«En directo» está desactivado al abrir la web. Si lo activas, la consulta de sismos se repite cada 45 segundos.

### Lo que se ha dejado fuera

- **Previsión de réplicas y probabilidades a 1, 10 y 50 años.** Eran cálculos propios proyectados desde
  catálogos de días, sin una fuente oficial que los respaldara.
- **Simulador de alerta temprana.** No estaba conectado a ninguna red de alerta: usaba velocidades de onda
  fijas y un retardo elegido a mano.

---

## Fuentes de datos

1. **EMSC/SeismicPortal** en Europa y el Mediterráneo.
2. **USGS** en el resto. Si uno falla, se prueba el otro.
3. **OpenStreetMap** para el mapa de fondo, con su atribución visible y enlazada.
4. **Nomenclátor del CNIG** para buscar municipios. Va incluido en la web: el nombre que escribes no se envía a ningún buscador.

El aviso de privacidad de la web explica qué recibe cada servicio.

Las condiciones de cada fuente están en [Licencias](#licencias).

### Municipios de España

`municipios.js` es una obra derivada de NGMEP CC-BY 4.0 [ign.es](https://www.ign.es/).

- **Origen:** [Nomenclátor Geográfico de Municipios y Entidades de Población](https://centrodedescargas.cnig.es/CentroDescargas/nomenclator-geografico-municipios-entidades-poblacion),
  del Instituto Geográfico Nacional, descargado del CNIG. Fichero `MUNICIPIOS.csv`.
- **Edición:** 31 de marzo de 2026. Descarga del 1 de enero de 2027.
- **Licencia:** la de la Orden FOM/2807/2015, compatible con CC BY 4.0. Obliga a citar el origen. La licencia MIT de este repositorio no cubre estos datos.
- **Qué contiene:** 8.132 registros, incluidas Ceuta y Melilla. No incluye pueblos, barrios ni pedanías que no sean municipio.

Cambios sobre el CSV:

1. Conversión de Windows-1252 a UTF-8.
2. Solo quedan `COD_INE`, `NOMBRE_ACTUAL`, `PROVINCIA`, `LATITUD_ETRS89_REGCAN95` y `LONGITUD_ETRS89_REGCAN95`.
3. El código se reduce a sus cinco primeras cifras, las del municipio. Las otras seis son ceros en todos los registros.
4. Las coordenadas pasan de coma a punto decimal y se redondean a cuatro decimales, unos 11 metros.
5. Los nombres de provincia se guardan una sola vez y se enlazan por las dos primeras cifras del código.

Los nombres son los oficiales. Si tienen dos formas, como «Xàbia/Jávea», se encuentran por cualquiera de ellas.
Cuando dos municipios se llaman igual, la web añade la provincia.

---

## Despliegue

GitHub Pages desde la rama `main`, carpeta raíz.

> **Nota:** Chrome cachea agresivamente. Tras actualizar, `Ctrl+F5` o probar en incógnito.
> Por eso la versión y la fecha están visibles en el pie: si no coinciden, es caché.

---

## Personalización

**Contacto.** El correo aparece en `index.html`: en el bloque `contacto`, en el aviso de privacidad y en la constante `MAILTO`.

**Ciudades internacionales.** En la lista `INTERNACIONALES`: `['Nombre','Nombre en inglés si cambia', lat, lon, 'código-país']`.
El código de país selecciona el organismo oficial y el número de emergencias. Los municipios de España están en `municipios.js`.

**Recursos oficiales.** En el objeto `RECURSOS`. Si un país no está, se usa un texto genérico
en vez de inventar un teléfono.

---

## Notas técnicas

- **Idioma:** la primera visita usa el del navegador; después, el que elijas. En inglés están los controles, «Qué ha pasado»,
  «Mapa y lista», la privacidad y la presentación de cada módulo. Los resultados de los módulos de cálculo siguen en español, con un aviso.
- **Declusterizado:** Gardner-Knopoff (1974). Elegido por transparente, no por óptimo.
  Reasenberg y ETAS son mejores pero mucho más difíciles de auditar.
- **Omori:** solo se ajusta a réplicas ya registradas y la curva no pasa de la última. `c` fijado en 0,01. Con series cortas, `c` y `p` están tan correlacionados que
  ajustar ambos da números bonitos y poco fiables.
- **Comparación con terremotos lejanos:** un terremoto cuenta como lejano si está a más de 1.000 km del borde de la región.
  Medirlo desde el centro incluía terremotos de la propia región, como los de Turquía de 2023 en el Mediterráneo.
- **Gráficos:** cada `<canvas>` lleva nombre accesible y una descripción desplegable generada con los mismos datos.
- **Radio de los grupos:** es lo que más cambia el resultado. Por eso está a la vista.
  En la Vega de Granada, con 2 km salen varios grupos; con 10 km, uno.
- **Móvil:** barra inferior con iconos SVG propios por debajo de 820 px; navegación superior arriba.

---

## Licencias

### Código

[MIT](LICENSE), © 2026 Julián Urrea Echeverry. Puedes usarlo, cambiarlo y compartirlo si mantienes el aviso de copyright y la licencia.

Si reutilizas esto, agradezco una mención a Julián Urrea y un enlace a
[bionicablog.github.io](https://bionicablog.github.io).

Los textos divulgativos están bajo CC BY-NC-SA 4.0.

### Datos, mapa y librerías de terceros

La licencia MIT no los cubre. Cada uno mantiene sus condiciones:

| Qué | Condiciones |
|---|---|
| Sismos de EMSC | [CC BY 4.0](https://www.seismicportal.eu/fdsn-wsevent.html). Hay que citar a EMSC. |
| Sismos consultados a través del USGS | Proceden de varias redes. Mira la nota bajo esta tabla. |
| Mapa de OpenStreetMap | Datos con licencia [ODbL](https://www.openstreetmap.org/copyright) y [condiciones de uso del servidor](https://operations.osmfoundation.org/policies/tiles/). El crédito debe verse en el mapa. |
| Municipios del nomenclátor | Obra derivada de NGMEP CC-BY 4.0 [ign.es](https://www.ign.es/). |
| Leaflet 1.9.4 | [BSD de dos cláusulas](https://github.com/Leaflet/Leaflet/blob/v1.9.4/LICENSE). |
| Barlow Condensed e IBM Plex Mono | SIL Open Font License 1.1, servidas por Google Fonts. |

Los datos consultados a través del USGS proceden del catálogo ANSS ComCat, que reúne registros del USGS y de otras redes sísmicas. Consulta [el catálogo](https://earthquake.usgs.gov/data/comcat/) para ver la procedencia de los registros y la [política de créditos del USGS](https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits) para sus condiciones de reutilización.

---

## Contribuir

Si ves un error o algo que se pueda explicar mejor, escríbeme.

Lo que sé que falta:

- [ ] El color hace demasiado trabajo (accesibilidad para daltonismo)
- [ ] Traducir al inglés los resultados de los módulos de cálculo
- [ ] Marcar las profundidades «0 km» como valor por defecto, no como medida
- [ ] Explicar la jerga (b-value, Mc, R²) con notas contextuales

---

**Julián Urrea** · Granada · [loquenadieteexplica.blog@gmail.com](mailto:loquenadieteexplica.blog@gmail.com)
