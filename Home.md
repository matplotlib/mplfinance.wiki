# mplfinance TODO

- README use absolute (versus relative) links in "Contents" section, so that the links will work on PyPI.
  - note: this will mean links on PyPI will send user back to analogous place in README on GitHub, due to the limitations described here: https://github.com/pypa/warehouse/issues/4064

- README near bottom, link to examples **folder** (*not* to a specific example notebook).<br>**Better yet** remove this section and create an *Examples* section (with its own internal link) near the top of the README.
  - clean up examples folder (create `scratch` subfolder).

- "to be deprecated" warning for mpl-finance APIs.<br>(Can these be coded to write out only once after import?)
  - https://github.com/matplotlib/matplotlib/blob/0ea20132e306c4607617b61dca7143ea34d30ad0/lib/matplotlib/cbook/deprecation.py#L114-L170
  - https://github.com/matplotlib/matplotlib/blob/0ea20132e306c4607617b61dca7143ea34d30ad0/lib/matplotlib/cbook/deprecation.py#L56-L111
- Prioritize:
  - Customizing the Appearance of Plots
  - Technical Studies
  - `noshow=True` and return fig and [axes].<br>or, alternatively, accept `axis=ax` on which to plot OHLC or candlestick data.
  - fix and/or replace old matplotlib finance documentation:<br>https://matplotlib.org/api/finance_api.html
  
