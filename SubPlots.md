## Design / Plans for Implementing SubPlots in `mplfinance`

* There will be two ways to configure subplots in mplfinance:
  - The simple method
  - The matplotlib method
---
### The Simple Method
* The simple method ***will be easy to use and will require little or no knowledge of matplotlib***.  It will, however, have some limitations (described below) that will none-the-less allow it to handle 90% of the most common types of financial plots and market studies that people want to do.
* The simple method will have the following limitations on its capabilities:  
   - There will be a maximum of 3 subplots.
   - The subplots are always stacked vertically.
   - There will be only one x-axis that all three subplots share.
* This simple method is adequate to plot: 
  - ohlc, candlesticks, etc.
  - with volume, and 
  - with one, or two, common studies such as:
    - MACD, Bollinger, Accumulation/Distribution Oscillator, Commodity Channel Index, Directional Movement Index, Etc.

---
### The Matplotlib Method
* The `matplotlib` method requires that the user call various matplotlib methods, external to `mplfinance`, to create a Figure and Axes (SubPlots), and then pass these into `mpf.plot()`.
  - The user then is responsible to configure the size and location of the various Axes objects within the Figure.
  - The user is also responsible to ***display*** the Figure (as mplfinance will not `show()` the Figure).
* It is expected (depending whether I run into problems or not when I start coding this) that this Matplotlib Method will give the user enough full control over the Figure and Axes to do whatever they want that matplotlib can do.
  - This potentionally includes plotting additional data, and/or plotting multiple ohlc/candlestick plots on the same axes, placing multiple candlestick plots side-by-side, etc.
  - This also should include the ability to do **event handling** and/or **monitoring** (live updating) on the plot.



