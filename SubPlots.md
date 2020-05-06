## Design / Plans for Implementing SubPlots in `mplfinance`
---
* There will be two ways to configure subplots in mplfinance:
  - The **Simple Method**
  - The **Matplotlib Method**
---
### The Simple Method
* The Simple Method ***will be easy to use and will require little or no knowledge of matplotlib***, but will have some limitations (described below)
* Despite these limitations, the Simple Method will handle 90% of the most common types of financial plots and market studies that people want to do.
* The simple method will have the following limitations on its capabilities:  
   - There will be a maximum of 3 subplots.
   - The subplots are always stacked vertically.
   - There will be only one x-axis that all three subplots share.
* This simple method is adequate to plot: 
  - ohlc, candlesticks, etc.
  - with volume, and 
  - with one, or two, common studies such as:
    - MACD, Bollinger, Accumulation/Distribution Oscillator, Commodity Channel Index, Directional Movement Index, Etc.

* TODO:
  - add hlines,vlines, etc. to make_addplot()
  - make_addplot() support all types and kwargs that plot() does?? (_except_ kwarg `addplot=` itself)


---
### The Matplotlib Method
* The `matplotlib` method requires the user to call various matplotlib methods, external to `mplfinance`, in order to create a Figure and Axes (**SubPlots**) that the user then passes into `mpf.plot()`.
  - **The user is responsible** to configure the size and location of the Axes objects within the Figure.
  - **The user is responsible** to display the Figure (as mplfinance will not `show()` the Figure).
* It is expected that this Matplotlib Method will give the user enough full control over the Figure and Axes to do whatever they want to do that matplotlib can do.  This includes:
  - plotting additional data (such as study data from multiple studies, trading signals, etc.) on as many subplots as desired.
  - plotting multiple ohlc/candlestick plots on the same axes.
  - plotting multiple candlestick plots side-by-side, or in any other geometry desired.
  - It is expected that this Matplotlib Method will also provide the ability to do **event handling** and/or **monitoring** (live updating), but presently I'm not 100% sure about this (due to my own limited experience with matplotlib event handling and monitoring).
---