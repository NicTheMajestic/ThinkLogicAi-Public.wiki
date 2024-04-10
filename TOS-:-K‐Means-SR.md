# *Description*

Introducing our latest algorithmic marvel: the K-Means Support and Resistance, now available in our library for traders seeking precision and efficiency in market analysis. This cutting-edge algorithm harnesses the power of K-Means clustering to identify key support and resistance levels with unparalleled accuracy. By applying sophisticated clustering techniques, our algorithm dynamically adapts to market conditions, providing traders with real-time insights into optimal entry and risk analysis. What's more, this method offers clear defined stops by assessing each cluster's distribution, ensuring traders have a clear understanding of risk management. Say goodbye to guesswork and hello to data-driven decision-making with the K-Means Support and Resistance Detector, your indispensable tool for navigating today's complex markets. Access it now in our library and revolutionize your trading strategy.

# **Algorithm Description**
The K-Means algorithm is a clustering technique used in machine learning to partition a dataset into distinct groups, or clusters, based on similarity. It works by iteratively assigning data points to the nearest cluster centroid and then updating the centroids to the mean of the data points assigned to each cluster. This process continues until the centroids no longer change significantly or a specified number of iterations is reached. The result is a set of clusters where data points within the same cluster are more similar to each other than to those in other clusters, enabling pattern recognition and data segmentation for various analytical tasks.

### **K-means Distance Metrics**

**Euclidean Distance**

+ Simplicity and Intuitiveness: Euclidean distance is straightforward and easy to understand. It measures the straight-line distance between two points in a multidimensional space, which aligns with our intuitive understanding of distance in Euclidean geometry.
+ Euclidean Distance = $\sqrt{{(x_2 - x_1)^2 + (y_2 - y_1)^2 + \ldots + (z_2 - z_1)^2}}$

# *User Inputs*

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/input_kmean_sr.JPG" 
        width="600" 
        height="250" />
</p>

### **train:** 
The amount of bars to estimate the k means algorithm on. This should be adjusted along with the chart interval (shown in chart settings section) so that it includes where recent price action as has been.  For example it makes no sense for the user to include time on a daily chart from 20 years ago where price has already far surpassed that price.

### **plot band:** 
This will plot the 1 standard deviation band around each cluster when set to yes.  Selecting no will just show the cluster center line.  To get the most out of this algorithm, this should be set to yes.

### **Plot out sample:** 
When set to yes, this will produce a vertical green dotted line on the chart labeled "TEST START".  All data before this line was used to train the K means model and all data after this shows how price would behave around those cluster zones in real time.  This should be set to yes so the user can see how price behaves around clusters that have been estimated.  Also, if the user wants to include the most recent data, they would adjust the train input so that the "TEST START" vertical line is as close to the current day as possible.  Note: it is not necessary to keep adjusting intraday.  If you want to use this on an intraday chart and use the most recent data, just adjust so that the "TEST START" vertical dotted line is up to the day prior.

### **Show labels:** 
When set to yes, this will display a bubble above the cluster that shows the bubble density.  Higher density bubbles means more data is assigned within that cluster and historically price has been in that cluster zone more.  The density percent is relative to all data the k means algorithm was trained on.

### **k:** 
The number of clusters to choose from.  A good thing to remember is longer time horizons will require more price clusters, and intraday will most likely be less clusters.

# *Chart Settings*

Implementing this algorithm requires a lot of computational power.  Load times could take awhile and there is a minimum of certain chart settings that are needed.  This section will identify settings to reduce errors and how to resolve them when they appear.

## **Symbol Type**
This indicator does not do well on lower time frames and is more of an investing strategy.  To get the best results, use this on a daily time frame chart and only use stock tickers and not futures symbols when looking at  a chart.

## **Chart Error (Exclamation Point)**:
   - Results from too many iterations due to a high lookback setting, causing the chart to fail to run or load properly.  This will appear as an 
     explanation point in the top left corner of the chart.  The error will read "Calculation involves too many historical bars..."

<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_error.png" 
        width="600" 
        height="400" />
</p>

   - **Solution**: Resolve by decreasing the lookback parameter to enable the chart to run smoothly and load without errors.


## **Algorithm Error (Bar Requirement Label)**:
   - Arises from issues within the algorithm's logic or implementation, possibly leading to incorrect computations or unexpected behavior when processing 
     input data.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/eigen_error.JPG" 
        width="400" 
        height="50" />
</p>

   - **Solution**: Address by either reducing the lookback required or increasing the bar numbers on the chart to accommodate the algorithm's requirements and ensure accurate processing of data.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_setting_1.png" 
        width="1200" 
        height="400" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_setting_2.png" 
        width="400" 
        height="600" />
</p>




This algorithm is based on training data and testing data.  If the algorithm doesn't have enough training data to calculate the algorithm, then it will never converge to the cluster centers.  If the following error occurs:
![](https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/bar_error.JPG)\
Then the user must increase the bar number or reduce the training amount.  This error can be overcome in the following ways:
+ The user can increase the training bar number by increasing the number of bar on the char by clicking on the time frame setup and increasing the time interval. See below:
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_setting_1.png" 
        width="1200" 
        height="400" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_setting_2.png" 
        width="400" 
        height="600" />
</p>

+ The user can also just decrease the train number in user settings.



# *Usage*
Understanding phase shifts is essential for the application of this indicator, as they signify not only a change in momentum but also a change in trend within the market.

### 1. **Pivot Reversal Method**: 
Traders aim to capitalize on potential trend reversals by waiting for price to enter a cluster zone identified by the K-Means Support and Resistance Detector, coinciding with a change in phases signaled by another indicator. Upon confirmation within a cluster, the trader enters a trade against the prevailing trend, placing a clear stop approximately 1 standard deviation below the cluster for risk management. Below is an example of how this may work.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/sr_use_1.png" 
        width="1100" 
        height="350" />
</p>


**Example 1**\
This example shows two opportunities to go long on a trend reversal.  Each entry is done on when the phase shift indicator signals a shift in momentum within a cluster zone and a stop is placed at the bottom of the cluster. Note: The clusters identified in this analysis are entirely out of sample, derived from data preceding the current analysis. This signifies that the price may exhibit pivot behavior around these identified areas, extrapolated from training on data not encompassed in the current trading dataset, thereby instilling confidence in the trader due to the genuine out-of-sample testing nature of the analysis.


### 2. **Continuation Method**: 
Conversely, traders employing a continuation strategy wait for price to enter a cluster zone as identified by the K-Means Support and Resistance Detector, viewing it as an opportunity to enter a trade in alignment with the current trend. To manage risk, a stop is placed below (if long) or above (if short) at the 1 standard deviation mark of the cluster, while profit targets aim for the next cluster above (for long trades) or below (for short trades) entry to capture potential continuation movements.  Below is an example of this strategy.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/sr_use_w_target.JPG" 
        width="1100" 
        height="600" />
</p>

**Example 2**\
This example shows a continuation entry along with a stop and two possible targets.  The trader would enter on a phase shift  and place a stop below the cluster standard deviation.  After entry the trader could take profits at target 1, or move the stop below the second cluster at target 1 and aim for target 2.Note: The clusters identified in this analysis are entirely out of sample, derived from data preceding the current analysis. This signifies that the price may exhibit pivot behavior around these identified areas, extrapolated from training on data not encompassed in the current trading dataset, thereby instilling confidence in the trader due to the genuine out-of-sample testing nature of the analysis.
