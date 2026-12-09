# Matriz eléctrica renovable en las 6 mayores economías de Latam (1990-2021)

> Estado: plan de análisis registrado. Todavía no hay cálculos ni gráficos.

## Pregunta

¿Cómo cambió la participación de las renovables en la generación eléctrica de Brasil, México, Argentina, Colombia, Chile y Perú entre 1990 y 2021, y cuánto de esa participación corresponde a hidroeléctrica?

Es un análisis descriptivo. No calcula correlaciones ni explica causas.

## Plan de análisis

**Países:** las 6 mayores economías de Latam por PIB nominal 2025 (Banco Mundial): Brasil, México, Argentina, Colombia, Chile y Perú.

**Período:** 1990-2021, el rango común de las tres series. Los datos de hidroeléctrica de 2022-2025 no se usan.

**Enfoque:** cada país se compara contra sí mismo en el tiempo.

**Cálculos por país:**

1. Participación renovable total en 1990 y en 2021 (%).
2. Cambio entre ambos años en puntos porcentuales (pp).
3. Lo mismo para hidroeléctrica y para renovables sin hidroeléctrica.
4. Peso de la hidroeléctrica dentro de las renovables en 1990 y 2021: hidro / (hidro + renovables sin hidro).
5. Complemento: promedio simple de las participaciones anuales de 1990-1994 y de 2017-2021, y su diferencia en pp. La generación hidroeléctrica varía según la hidrología de cada año, así que comparar solo dos años puede ser engañoso.

**Comprobación de consistencia:** para cada país y año se calcula (hidro + renovables sin hidro) - total renovable. Toda diferencia mayor a 1 pp en valor absoluto se lista y se documenta como limitación. No se corrigen ni se ajustan los datos.

**Visualizaciones:**

- Líneas: participación renovable total por país, 1990-2021.
- Barras apiladas: hidroeléctrica y renovables sin hidroeléctrica.
- Segmentación por país.

## Datos y fuentes

Banco Mundial, World Development Indicators (DataBank). Fuente original: Agencia Internacional de Energía (IEA).

| Indicador | Código | Disponible | Fecha de consulta |
|---|---|---|---|
| Renewable electricity output (% of total electricity output) | EG.ELC.RNEW.ZS | 1990-2021 | Pendiente |
| Electricity production from renewable sources, excluding hydroelectric (% of total) | EG.ELC.RNWX.ZS | 1990-2021 | Pendiente |
| Electricity production from hydroelectric sources (% of total) | EG.ELC.HYRO.ZS | 1990-2025 | Pendiente |

## Datos faltantes

En la revisión previa, las dos series de renovables no tienen huecos en 1990-2021. En hidroeléctrica solo falta Perú en 2025, fuera del período analizado. Se confirmará al descargar los archivos definitivos. Los vacíos no se rellenan ni se estiman.

## Estructura del repositorio

```
matriz-electrica-renovable-latam/
├── datos/        archivos originales (_original) y copias de trabajo
├── dashboard/    archivo de Power BI
├── capturas/     imágenes del dashboard
└── README.md
```

## Resultados

Pendiente.

## Limitaciones

- La IEA a veces estima datos faltantes, ajusta definiciones y revisa sus series; puede haber cortes.
- "Renovables sin hidroeléctrica" no es solo solar y eólica: incluye otras fuentes, como geotermia, biomasa, biocombustibles y residuos.
- Las participaciones pueden no sumar 100 %.
- Se mide generación eléctrica, no capacidad instalada, ni consumo, ni el total de la energía del país.
- Una participación puede bajar aunque la generación renovable crezca, si las otras fuentes crecen más rápido.
- El período termina en 2021 y no refleja cambios posteriores.

## Cómo reproducirlo

1. Descargar cada indicador por separado desde el DataBank, con los seis países y los años disponibles.
2. Guardar cada archivo en `datos/` con el sufijo `_original` y trabajar sobre copias.
3. En Power Query: reemplazar `..` por null, anular la dinamización de los años y poner los nombres de países en español.
4. Unir las tres tablas por País y Año con combinación interna.
5. Abrir el archivo de Power BI de `dashboard/`.

## Cambios respecto al plan

Ninguno hasta ahora.
