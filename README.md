# Matriz eléctrica renovable en las 6 mayores economías de Latam (1990-2021)

> Estado: plan registrado y datos limpios y documentados. Dashboard y resultados pendientes.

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

En 36 de las 192 filas (6 países × 32 años), el indicador "renovable sin hidroeléctrica" tiene valores negativos. Una participación no puede ser negativa: en esas filas la hidroeléctrica supera al total renovable.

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
├── dashboard/    archivo de Power BI
├── capturas/     imágenes de comprobaciones y del dashboard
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
- La comprobación de suma (hidroeléctrica + renovable sin hidroeléctrica contra renovable total) dio diferencias nulas en las 192 filas (ruido de redondeo del orden de 10⁻¹⁴). Como coincide exactamente con total menos hidroeléctrica, la serie "sin hidroeléctrica" no parece una medición independiente, y esta comprobación no detecta errores por sí sola.
- En las 36 filas con valores negativos no se determinó cuál de las dos series (hidroeléctrica o total renovable) es la incorrecta, ni la causa.
- Las barras apiladas suman el total renovable por construcción.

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
5. Abrir el archivo de Power BI de `dashboard/`.

## Cambios respecto al plan

- Los tres indicadores se descargaron juntos en un solo archivo, en lugar de uno por descarga. No cambian los países, el período ni los cálculos.
- Se detectaron valores negativos en "renovable sin hidroeléctrica" en 36 de 192 filas: Argentina 1990-2018 (29) y Colombia en 2000 y 2013-2018 (7). En esas filas la hidroeléctrica supera al total renovable en la fuente. No se corrigieron ni estimaron: se conservó la columna original y se crearon `sin_hidro_valida` (negativos como nulos) e `incoherente_fuente` (marca 1/0).
- Se añadió una verificación de signo, porque la comprobación de suma resultó no informativa.
- La composición hidroeléctrica / no hidroeléctrica se analiza solo con filas válidas. Para Argentina no se calcula el cambio 1990-2021 de la composición, porque el valor de 1990 no es válido.
