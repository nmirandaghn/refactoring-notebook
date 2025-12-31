Convierte `@stats_refactored.ipynb` en un dashboard profesional de Streamlit con este diseño exacto:

## Estructura del Layout

- **Encabezado**: Título + filtro de rango de fechas (se aplica globalmente)
  - Título: izquierda
  - Filtro de rango de fechas: derecha
- **Fila de KPIs**: 4 tarjetas (Total de ciudadanos, Total de ciudadanos por género, Promedio de género por país, Total de estatus económico)
  - Indicadores de tendencia para Total de ciudadanos, Promedio de género por país y Total de estatus económico
  - Usa rojo para tendencias negativas y verde para tendencias positivas
- **Grid de Gráficos**: diseño 2x2
  - Gráfico de línea de tendencia poblacional:
    - línea sólida para el período actual
    - línea punteada para el período anterior
    - Añade líneas de cuadrícula para facilitar la lectura
    - Formato del eje Y - muestra valores como 300K en lugar de 300,000
  - Gráfico de barras de top 10 categorías ordenado descendentemente:
    - Usa gradiente azul (tonos claros para valores menores)
    - Formatea valores como 300K y 2M
  - Mapa coroplético: Mapa de países centroamericanos codificado por colores según cantidad poblacional
    - Usa gradiente azul
  - Gráfico de barras mostrando distribución por grupos de edad:
    - eje x: Grupos de edad (0-14, 15-24, 25-54, 55-64, 65+)
    - eje y: Porcentaje de población
- **Fila Inferior**: 2 tarjetas
  - PIB per cápita promedio con indicador de tendencia
  - Tasa de Pobreza:
    - Número grande con indicador visual
    - Subtítulo: "Tasa de Pobreza Promedio"

## Requisitos Clave

- Usa Plotly para todos los gráficos
- Los filtros deben actualizar los gráficos correctamente
- Estilo profesional con flechas/colores de tendencia
- No uses íconos
- Usa alturas uniformes de tarjetas para cada fila
- Muestra dos decimales para cada indicador de tendencia
- Incluye requirements.txt y Results.md
