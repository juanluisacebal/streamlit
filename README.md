# streamlit

Pruebas de apps con [Streamlit](https://streamlit.io/) para visualización de datos.

| App | Qué hace |
|-----|----------|
| `app3.py` | Grafo de artistas de MusicBrainz (nodos y aristas desde CSV) dibujado con NetworkX y PyVis. |
| `app4.py` | Cuestionario de preguntas aleatorias (JSON) con usuarios en SQLite y gráficos con Matplotlib. |
| `app5.py` | Visualización de Netflix: catálogo (`netflix_titles.csv`) y cotización de la acción (`netflix_stock*.csv`, descargada con yfinance) con Plotly. |

## Uso

```bash
pip install streamlit pandas plotly yfinance networkx pyvis matplotlib
streamlit run app5.py
```

Las rutas de datos de `app3.py` (`/tmp/musicbrainz_data/`) y `app5.py` (`/home/juanlu/streamlit/`) están escritas a mano y hay que adaptarlas a tu equipo. `app4.py` espera una carpeta `questions/` junto al script.
