# Plotly

## Plotting large datasets:
- worked well across tabs, multiple plots, and 1M point
- to reduce rendering time and memory usage, possible solutions:
* plotly marker has max display, which limits number of plots displayed. Needs further investigation on backend algo.
* for plots that do not require all points (eg. volcano): sort the points based on their importance, eg. test statistics and give those points priority. Inform users that this is happening.
* Datashader: currently only available in Python.

## Creating subplots (grids) with plotly:
* Trellis displays with `subplot()`
* Bootstrap grid layout 
* CSS flexbox
* examples here: https://plotly-r.com/arranging-views.html#fig:subplot-trellis

