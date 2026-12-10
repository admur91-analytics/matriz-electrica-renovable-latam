# Matriz eléctrica renovable en las 6 mayores economías de Latam (1990-2021)

> Estado: completo (datos limpios, dashboard en Power BI, resultados y limitaciones documentados).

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
| Renewable electricity output (% of total electricity output) | EG.ELC.RNEW.ZS | 1990-2021 | [2026-12-08] |
| Electricity production from renewable sources, excluding hydroelectric (% of total) | EG.ELC.RNWX.ZS | 1990-2021 | [2026-12-08] |
| Electricity production from hydroelectric sources (% of total) | EG.ELC.HYRO.ZS | 1990-2025 | [2026-12-08] |

Los tres indicadores se descargaron juntos en un solo archivo.

## Datos faltantes

No hay valores vacíos en los tres indicadores para 1990-2021. En hidroeléctrica solo falta Perú en 2025, fuera del período analizado. Los vacíos no se rellenan ni se estiman.

### Inconsistencias detectadas en la fuente

En 36 de las 192 filas (6 países × 32 años), el indicador "renovable sin hidroeléctrica" en el archivo original tiene valores negativos. Una participación no puede ser negativa: en esas filas la hidroeléctrica supera al total renovable.

| País | Años afectados | Filas |
|---|---|---|
| Argentina | 1990-2018 | 29 |
| Colombia | 2000 y 2013-2018 | 7 |

Los otros cuatro países no presentan valores negativos. No se corrigieron ni estimaron los valores: se documentan (ver "Cambios respecto al plan").

## Estructura del repositorio

```
matriz-electrica-renovable-latam/
├── datos/
│   ├── wdi_electricidad_renovable_latam_original.xlsx   (descarga sin tocar)
│   └── wdi_electricidad_renovable_latam.xlsx            (copia de trabajo con Power Query)
├── dashboard/
│   └── matriz_electrica_renovable_latam.pbix
├── capturas/     imágenes de comprobaciones y del dashboard
└── README.md
```

## Resultados

![Dashboard](capturas/dashboard_matriz_electrica.png)

Cambios entre 1990 y 2021, en puntos porcentuales (pp), calculados solo con filas válidas (`incoherente_fuente` = 0). Valores tomados de la tabla del dashboard.

![Tabla de cambios 1990-2021](capturas/tabla_cambios_1990_2021.png)

| País | Renovable total 1990 → 2021 (%) | Cambio (pp) | Hidro 1990 → 2021 (%) | Cambio (pp) | Sin hidro 1990 → 2021 (%) | Cambio (pp) |
|---|---|---|---|---|---|---|
| Brasil | 94,50 → 77,38 | -17,13 | 92,77 → 55,30 | -37,47 | 1,73 → 22,08 | +20,35 |
| Chile | 53,84 → 48,08 | -5,76 | 48,60 → 21,98 | -26,61 | 5,24 → 26,10 | +20,86 |
| Colombia | 76,38 → 76,20 | -0,19 | 75,63 → 75,20 | -0,43 | 0,75 → 1,00 | +0,24 |
| México | 24,69 → 23,38 | -1,32 | 20,27 → 10,00 | -10,27 | 4,43 → 13,38 | +8,95 |
| Perú | 76,80 → 61,78 | -15,02 | 75,82 → 56,00 | -19,82 | 0,98 → 5,78 | +4,79 |
| Argentina | sin dato válido en 1990 → 25,54 | n. c. | sin dato válido en 1990 → 16,47 | n. c. | sin dato válido en 1990 → 9,06 | n. c. |

n. c.: no calculable, porque el valor de 1990 no es válido.

Peso de la hidroeléctrica dentro del total renovable (hidro / total renovable). Los valores de 1990 se calcularon dividiendo las cifras de la tabla anterior; los de 2021 salen del dashboard.

| País | 1990 | 2021 |
|---|---|---|
| Brasil | 98 % | 71 % |
| Chile | 90 % | 46 % |
| Colombia | 99 % | 99 % |
| México | 82 % | 43 % |
| Perú | 99 % | 91 % |
| Argentina | n. c. | 65 % |

### Lo que muestran los datos

- La participación renovable total bajó entre 1990 y 2021 en los cinco países con 1990 válido. Las mayores caídas fueron Brasil (-17,1 pp) y Perú (-15,0 pp); en México (-1,3 pp) y Colombia (-0,2 pp) casi no cambió.
- La participación hidroeléctrica bajó en los cinco, y la parte renovable sin hidroeléctrica subió en los cinco. En ninguno de los cinco la subida compensó del todo la caída de la hidroeléctrica (en Colombia ambos cambios son mínimos).
- La subida de la parte sin hidroeléctrica fue mayor en Chile (+20,9 pp) y Brasil (+20,4 pp), seguidos de México (+9,0 pp) y Perú (+4,8 pp).
- El peso de la hidroeléctrica dentro de las renovables bajó con fuerza en Chile (de 90 % a 46 %), México (de 82 % a 43 %) y Brasil (de 98 % a 71 %). En Colombia siguió en 99 % y en Perú bajó de 99 % a 91 %.
- Argentina solo tiene datos válidos en 2021: 25,5 % de renovables en la generación eléctrica, de las cuales el 65 % es hidroeléctrica.

### Lo que no muestran

- Los datos describen cambios en la **participación**, no en la cantidad generada. Una participación puede bajar aunque la generación renovable crezca, si otras fuentes crecen más rápido.
- No explican las causas de los cambios.
- Comparar solo 1990 y 2021 puede verse afectado por la hidrología de cada año (ver Limitaciones).

## Limitaciones

- La IEA a veces estima datos faltantes, ajusta definiciones y revisa sus series; puede haber cortes.
- "Renovables sin hidroeléctrica" no es solo solar y eólica: incluye otras fuentes, como geotermia, biomasa, biocombustibles y residuos.
- Las participaciones pueden no sumar 100 %.
- Se mide generación eléctrica, no capacidad instalada, ni consumo, ni el total de la energía del país.
- Una participación puede bajar aunque la generación renovable crezca, si las otras fuentes crecen más rápido.
- El período termina en 2021 y no refleja cambios posteriores.
- La comprobación de suma (hidroeléctrica + renovable sin hidroeléctrica contra renovable total) dio diferencias nulas en las 192 filas (ruido de redondeo del orden de 10⁻¹⁴). Como coincide exactamente con total menos hidroeléctrica, la serie "sin hidroeléctrica" no parece una medición independiente, y esta comprobación no detecta errores por sí sola.
- En las 36 filas con valores negativos no se determinó cuál de las dos series (hidroeléctrica o total renovable) es la incorrecta, ni la causa.
- Las barras apiladas suman el total renovable por construcción.
- Los cambios se calculan entre dos años puntuales. La generación hidroeléctrica varía con la hidrología de cada año, y 2021 fue un año de crisis hídrica severa en Brasil ([Pesquisa FAPESP](https://revistapesquisa.fapesp.br/en/shortage-risk/)), por lo que el cambio de Brasil entre 1990 y 2021 podría estar exagerado. No se calcularon los promedios de períodos que contemplaba el plan (ver "Cambios respecto al plan").

## Cómo reproducirlo

1. Descargar los tres indicadores desde el DataBank del Banco Mundial, con los seis países y los años disponibles.
2. Guardar el archivo en `datos/` como `wdi_electricidad_renovable_latam_original.xlsx` y trabajar sobre una copia (`wdi_electricidad_renovable_latam.xlsx`).
3. En Power Query:
   - Usar la primera fila como encabezado y quitar las filas de notas del final.
   - Anular la dinamización de las columnas de años.
   - Reemplazar `..` por null en la columna de valores.
   - Extraer el año (primeros 4 caracteres) y filtrar 1990-2021.
   - Convertir los valores a número decimal usando la configuración regional Inglés (Estados Unidos).
   - Poner los nombres de países en español.
   - Dinamizar por código de serie sin agregar y renombrar las columnas: `renovable_total`, `renovable_sin_hidro`, `hidroelectrica`.
   - Agregar `sin_hidro_valida` (igual a `renovable_sin_hidro`, pero null si es negativo) e `incoherente_fuente` (1 si `renovable_sin_hidro` es negativo, 0 si no).
   - Cerrar y cargar como tabla `matriz_electrica`.
4. Resultado esperado: 192 filas, de las cuales 36 tienen `incoherente_fuente` = 1.
5. Abrir el archivo de Power BI de `dashboard/`. Las medidas de cambio 1990-2021 usan solo filas con `incoherente_fuente` = 0 y quedan en blanco cuando falta alguno de los dos años.

## Cambios respecto al plan

- Los tres indicadores se descargaron juntos en un solo archivo, en lugar de uno por descarga. No cambian los países, el período ni los cálculos.
- Se detectaron valores negativos en "renovable sin hidroeléctrica" en 36 de 192 filas: Argentina 1990-2018 (29) y Colombia en 2000 y 2013-2018 (7). En esas filas la hidroeléctrica supera al total renovable en la fuente. No se corrigieron ni estimaron: se conservó la columna original y se crearon `sin_hidro_valida` (negativos como nulos) e `incoherente_fuente` (marca 1/0).
- Se añadió una verificación de signo, porque la comprobación de suma resultó no informativa.
- La composición hidroeléctrica / no hidroeléctrica se analiza solo con filas válidas. Para Argentina no se calcula el cambio 1990-2021, porque el valor de 1990 no es válido.
- No se calculó el complemento del punto 5 del plan (promedios de 1990-1994 y 2017-2021 y su diferencia). Los cambios se basan solo en 1990 y 2021 y deben leerse con la cautela indicada en Limitaciones.
- El peso de la hidroeléctrica en 1990 (punto 4 del plan) no se calculó como medida en Power BI: se obtuvo dividiendo las cifras de la tabla de resultados.
