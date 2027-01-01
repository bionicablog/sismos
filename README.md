# Suite Sísmica

Herramienta web para consultar y entender la actividad sísmica registrada en cualquier punto del mundo.
Datos en vivo de EMSC y USGS, estadística descriptiva y explicación en lenguaje llano. No predice terremotos ni emite alertas.

**En vivo:** https://bionicablog.github.io/sismos/

---

## Qué es esto

Esto empezó una madrugada de agosto de 2026, cuando la casa se movió y no entendía nada de lo
que estaba pasando. Podía haberme quedado con lo que se decía por ahí, pero prefiero mirar los datos.

No soy sismólogo. Los métodos que usa son públicos y llevan décadas contrastados
—Omori-Utsu, Gutenberg-Richter, Gardner-Knopoff—; la implementación es mía y ahí es donde puede
haber errores. Si ves alguno, el correo de contacto está al final de la página.

**No es un servicio oficial.** Para decisiones de seguridad, el IGN y Protección Civil.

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

| Módulo | Qué hace |
|---|---|
| **Resumen** | Qué se ha registrado, cómo va el ritmo y qué hacer. Generado a partir de los datos, no texto fijo. |
| **Mapa** | Catálogo en vivo, lista ordenable, refresco automático cada 45 s. |
| **Nidos** | Agrupa los sismos en focos y describe el ritmo y la geometría de cada uno por separado. |
| **Estadística** | Ritmo de réplicas registrado (ajuste de Omori-Utsu) y reparto por magnitud (Gutenberg-Richter). |
| **Contraste histórico** | Compara con el azar (Monte Carlo) los sismos de una región tras grandes terremotos lejanos ya ocurridos. Enlace en el pie, no en la barra. |

### Lo que se ha dejado fuera

- **Previsión de réplicas y probabilidades a 1, 10 y 50 años.** Eran cálculos propios proyectados desde
  catálogos de días, sin una fuente oficial que los respaldara.
- **Simulador de alerta temprana.** No estaba conectado a ninguna red de alerta: usaba velocidades de onda
  fijas y un retardo elegido a mano.

---

## Fuentes de datos

Cascada según la región consultada:

1. **EMSC/SeismicPortal** dentro de Europa y el Mediterráneo — mayor densidad de microsismos.
2. **USGS** en el resto del planeta, primero sus feeds precalculados (se regeneran cada ~60 s).
3. **Nominatim/OpenStreetMap** para geocodificación mundial.

El aviso de privacidad de la página detalla qué recibe cada servicio externo.

USGS es dominio público. EMSC es CC BY 4.0. Nominatim y OSM, ODbL.

---

## Despliegue

GitHub Pages desde la rama `main`, carpeta raíz.

> **Nota:** Chrome cachea agresivamente. Tras actualizar, `Ctrl+F5` o probar en incógnito.
> Por eso la versión y la fecha están visibles en el pie: si no coinciden, es caché.

---

## Personalización

**Contacto.** El correo aparece en `index.html`: en el bloque `contacto`, en el aviso de privacidad y en la constante `MAILTO`.

**Ciudades predefinidas.** En el objeto `CIUDADES`: `"nombre":[lat, lon, 'código-país']`.
El código de país selecciona el organismo oficial y el número de emergencias del módulo Resumen.

**Recursos oficiales.** En el objeto `RECURSOS`. Si un país no está, se usa un texto genérico
en vez de inventar un teléfono.

---

## Notas técnicas

- **Idioma:** detección automática en la primera visita (`navigator.language`), luego manda la
  preferencia guardada. Traducción parcial y deliberada: Resumen, navegación y seguridad en ES/EN;
  módulos técnicos solo en español, con aviso visible.
- **Declusterizado:** Gardner-Knopoff (1974). Elegido por transparente, no por óptimo.
  Reasenberg y ETAS son mejores pero mucho más difíciles de auditar.
- **Omori:** solo se ajusta a réplicas ya registradas y la curva no pasa de la última. `c` fijado en 0,01. Con series cortas, `c` y `p` están tan correlacionados que
  ajustar ambos da números bonitos y poco fiables.
- **Contraste histórico:** un terremoto cuenta como lejano si está a más de 1.000 km del borde de la región.
  Medirlo desde el centro incluía terremotos de la propia región, como los de Turquía de 2023 en el Mediterráneo.
- **Gráficos:** cada `<canvas>` lleva nombre accesible y una descripción desplegable generada con los mismos datos.
- **Radio de nidos:** decide el resultado más que ningún otro parámetro. Por eso está a la vista.
  En la Vega de Granada, 2 km separa los focos; 10 km los fusiona.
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

Si trabajas en sismología, geofísica o desarrollo y ves algo mejorable, escríbeme.
No busco validación — busco que esté bien hecho.

Lo que sé que falta:

- [ ] El color hace demasiado trabajo (accesibilidad para daltonismo)
- [ ] Traducción de los módulos técnicos
- [ ] Marcar las profundidades «0 km» como valor por defecto, no como medida
- [ ] Explicar la jerga (b-value, Mc, R²) con notas contextuales

---

**Julián Urrea** · Granada · [loquenadieteexplica.blog@gmail.com](mailto:loquenadieteexplica.blog@gmail.com)
