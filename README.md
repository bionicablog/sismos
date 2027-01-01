# Suite Sísmica · Sismos registrados por zona

¿Ha habido algún terremoto cerca? Preparé esta web para que puedas buscar una zona y ver qué sismos se han registrado, de dónde salen los datos y qué periodo estás mirando.

Soy Julián Urrea. Mi formación es en ortopedia técnica y este es un proyecto personal de desarrollo y divulgación. Para consultar información sísmica oficial y avisos, dejo enlazados el [IGN](https://www.ign.es/web/ign/portal/sis-catalogo-terremotos) y [Protección Civil](https://www.proteccioncivil.es/).

**Web:** https://bionicablog.github.io/sismos/

---

## Estructura

```
sismos/
├── index.html    # Todo: HTML, CSS y JS en un solo archivo
├── LICENSE       # MIT, para el código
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
4. **Nominatim/OpenStreetMap** para buscar lugares que no están en la lista local.

El aviso de privacidad de la web explica qué recibe cada servicio.

USGS es dominio público. EMSC es CC BY 4.0. OpenStreetMap, ODbL.

---

## Despliegue

GitHub Pages desde la rama `main`, carpeta raíz.

> **Nota:** Chrome cachea agresivamente. Tras actualizar, `Ctrl+F5` o probar en incógnito.
> Por eso la versión y la fecha están visibles en el pie: si no coinciden, es caché.

---

## Personalización

**Contacto.** El correo aparece en `index.html`: en el bloque `contacto`, en el aviso de privacidad y en la constante `MAILTO`.

**Lugares incluidos.** En la lista `LUGARES`: `['Nombre','Nombre en inglés si cambia', lat, lon, 'código-país']`.
El código de país selecciona el organismo oficial y el número de emergencias.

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
- **Nominatim** limita a ~1 petición/segundo. Con tráfico alto conviene un proxy propio.

---

## Licencia

Código bajo [MIT](LICENSE). Úsalo, cámbialo, mejóralo — solo mantén la mención.

Si reutilizas esto, agradezco una mención a Julián Urrea y un enlace a
[bionicablog.github.io](https://bionicablog.github.io).

Los textos divulgativos están bajo CC BY-NC-SA 4.0.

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
