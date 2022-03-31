## Section One:

In this article we describe some of the inner workings of plotting Time-Series data in general, and plotting Financial Markets Data in particular (which has some of its own quirks on Time-Series data).  The purpose is to provide a better understanding of these inner workings in order to help edge-case users achieve their goals.

To a large extent mplfinance hides these inner workings, with the following goal in mind: **Users should be able to express all datetimes in terms of Pandas Timestamps (or as python datetimes, or as strings, like "03/30/2022 16:00").**  

Unfortunately, for a small number of cases this goal is not yet achieved.  We are currently working on an enhancement to make this goal complete.  As you will see below, it is not as simple as one might at first think.  In the meantime, so that all mplfinance users can accomplish what they want to with the package, we present the following description of what's going on "under the hood" along with some suggestions for practical workarounds.

---

To begin with, `Matplotlib datetimes` are different from `Pandas Timestamps` and from `python datetimes` (which in turn are also different from each other).  Although it is relatively simple to convert from one to the other, in keeping with the mission of mplfinance, to make it easy for the user to plot financial market data, mplfinance does this conversion for you.  *Users should not have to worry or think about* `matplotlib datetimes`.

- **This has implications for people who choose [to work directly with the Matplotlib Figure and Axes objects](https://github.com/matplotlib/mplfinance/wiki/Acessing-mplfinance-Figure-and-Axes-objects) when working with mplfinance.**

In such cases users must be aware that the x-axis data ***may be matplotlib datetimes*** and that they may have to convert their own data.

- Notice that we said ***may be*** matplotlib datetimes: There is another wrinkle the requires mplfinance to internally deal with yet another representation or mapping of datetimes.

---

## Section Two:

Financial Market Data (that one can obtain from any number of market data sources) typical does ***not*** include rows for periods when the market was closed.  For example, daily data will not include data rows for weekends.  Hourly data, or minute-by-minute data, for more than one day, will not include data rows for nighttime hours when the market is closed.

---

For example, some daily data might look like this: 

**Notice that there are no rows for 03/19/2022 and 03/20/2022:**

| Date | Open | High | Low | Close |
| --- | --- | --- | --- | --- |
03/23/2022 | 446.9100 | 448.4900 | 443.7100 | 443.8000
03/22/2022 | 445.8600 | 450.5800 | 445.8600 | 449.5900
03/21/2022 | 444.3400 | 446.4600 | 440.6800 | 444.3900
03/18/2022 | 438.0000 | 444.8600 | 437.2200 | 444.5200
03/17/2022 | 433.5900 | 441.0700 | 433.1900 | 441.0700

---

**Similarly, the following minute-by-minute data set**

**contains no data from the market close at 16:00 on 3/29 until the market open at 09:30 on 3/30:**

| DateTime | Open | High | Low | Close |
| --- | --- | --- | --- | --- |
03/30 09:33 | 460.6900 | 460.8299 | 460.6000 | 460.6700
03/30 09:32 | 460.6250 | 460.7900 | 460.5700 | 460.6700
03/30 09:31 | 460.6858 | 460.7300 | 460.5400 | 460.6250
03/30 09:30 | 460.3400 | 460.7300 | 460.2900 | 460.6800
03/29 15:59 | 461.2900 | 461.6200 | 461.1100 | 461.5300
03/29 15:58 | 461.2500 | 461.4100 | 461.2300 | 461.3000
03/29 15:57 | 461.0850 | 461.2900 | 460.9200 | 461.2500
03/29 15:56 | 461.0550 | 461.1500 | 461.0400 | 461.0900

---

### When we tell Matplotlib that the x-axis is time, Matplotlib assumes the **time axis** as ***continuous*** (a reasonable assumption).

### This means that the time axis will display ***ALL*** times between the first time and the last time in the data set.
### The result is gaps in the plot *where there is NO trading data*:

![nontrading_gaps](https://user-images.githubusercontent.com/11164790/160944837-6275c51d-de81-41f9-87e2-685182505f94.png)

#### Similarly with minute-by-minute data over several trading days:

![iday_nontrading_gaps](https://user-images.githubusercontent.com/11164790/160945116-7c37d6ba-6dd1-401b-bce7-2ffcc21981ef.png)

---

## However, most people working with financial markets data ***prefer not to see these gaps.***

### **For this reason, in mplfinance, the default value for `show_nontrading` is `False`:**

![no_nontrading_gaps](https://user-images.githubusercontent.com/11164790/160945605-bfc7331a-4bdb-4b32-9650-d6548d9836a3.png)

![iday_no_nontrading_gaps](https://user-images.githubusercontent.com/11164790/160945615-c6af3a29-c7ec-4b43-a9f9-230e0702fc4d.png)

---

## The problem with *NOT* displaying Non-Trading periods is that, mathematically, THE TIME AXIS IS NOW DISCONTINUOUS with respect to time.

## So, while we don't see gaps in the plotted data, ***there are DISCONTINUITIES, in the x-axis itself.***

---

### What this means for mplfinance:

As mentioned above, when we squeeze out the non-trading gaps from market data (for example we put Monday right after Friday, or we put 09:30 Tuesday right after 16:00 Monday) we create discontinuities in the time-axis.  

This means that a particular small length of x-axis may correpsond to 1 day of time at one place on the axis, but the same length of axis may correspond to 2 days or 3 days or even 4 days at another place on the same axis.  (This has implications for drawing trend lines, and interpolating and extrapolating, as we will discuss below).

The underlying matplotlib Artists (graphics) code (as far as I know) does not support a discontinuous axis.  It treats every axis within an Axes object as continuous from its minimum to its maximum.  Therefore in order to plot a discontinuous time series, with no gaps (for example so Monday is right after Friday, and 09:30 Tuesday is rogjt after 16:00 Monday) *we need to provide the Axes object with a set of continuous data to use for the x-axis.* 
 This is simple to do as long as that data somehow maps to the discontinuous time series.  

*Mplfinance does this by using the **row** number of the DataFrame as the x-axis variable*.  For example, if the DataFrame contains 90 rows of data, then the x-axis variable will be a floating point number ranging from 0.0 to 89.  Mplfinance then **formats the x-axis datetimes** displayed along the axis by internally maintaining a mapping between the row number and the actual datetime.




The complexity here comes into play (as you mentioned) when you want to avoid gaps in the plot due to non-trading periods. There is no simple way to skip over datetimes that have no data associated with them. Essentially the x-axis then becomes non-linear, and discontinuous, with respect to time. One way to implement such a non-linear, discontinuous time axis, is to plot the data according to the row number in the dataframe (row number being linear and, at least in integer space, continuous). Then maintain a mapping between actual datetimes and row numbers or fractions thereof (for plotting purposes). This is how it is implemented inside mplfinance. For the most part, this is transparent to the user. For example, when using kwarg alines, users can specify dates or datetimes (even though the x-axis is row number) and mplfinance automatically finds the appropriate row number (or fraction thereof) where the aline vertex should be placed.

I say "for the most part" because when a user wants to do something with the Axes objects (from returnfig=True or when in external axes mode) then (as long as show_nontrading is False) then the user themselves must generate and use the datetime:row mapping.

I am currently working on an enhancement that will make this easier, exposing mapping transform functions which will allow users to work entirely in datetime space, which is clearly more intuitive in most situations.