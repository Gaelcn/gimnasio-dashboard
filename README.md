# Gimnasio: ¿dónde conviene invertir?

Proyecto final de **Análisis y Exploración de Datos (INC-2505)**, Instituto Tecnológico de Cuautla.
Autor: Gael Contreras Najera.

**App publicada:** https://REEMPLAZAR-CON-TU-URL.streamlit.app

## Situación y pregunta de decisión
Un gimnasio quiere que sus socios sean constantes y mejoren su rendimiento, pero no sabe si le conviene
invertir en entrenadores, horarios o tipos de rutina.

> ¿Qué factores explican mejor el progreso de los socios y dónde conviene invertir primero?

## Datos
150 socios **simulados** (semilla fija, reproducibles), sin datos personales ni de salud.
Se generaron con datos faltantes y errores de captura a propósito para practicar la limpieza.
Los resultados validan el método, no la realidad de un gimnasio.

## Qué incluye el análisis
| Etapa | Técnica |
|---|---|
| Estadística descriptiva | Media, mediana, desviación, rango, histogramas, diagramas de caja y regla de Tukey (IQR) |
| Preparación y limpieza | Imputación con la mediana, capping de errores extremos y estandarización z-score |
| Análisis inferencial | Prueba t con IC al 95 % (con entrenador vs. sin entrenador) y regresión con correlación de Pearson |
| Técnica de exploración | K-means con k elegido por coeficiente de silueta |
| Dashboard | Streamlit, con filtros, comparador, slider de k y simulador |

## Elementos interactivos
1. **Filtros** de rutina, horario y antigüedad.
2. **Comparador** de grupos y métricas.
3. **Slider de k** para los segmentos de K-means.
4. **Simulador** de un socio nuevo (mejora esperada, segmento y acción sugerida).

## Archivos
- `app_gimnasio.py`: la aplicación.
- `socios_limpios.csv`: datos simulados ya limpios.
- `requirements.txt`: dependencias.

## Ejecutar en local
```
python -m pip install -r requirements.txt
python -m streamlit run app_gimnasio.py
```
