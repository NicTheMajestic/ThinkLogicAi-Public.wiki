# *Description*

K-means clustering applied to technical indicators like ADX, RSI, and CCI in technical analysis aids in identifying upward and downward shifts in market phases.

1. **Market Phases Identification**: Traders use K-means clustering on ADX, RSI, and CCI to categorize market data into distinct clusters representing upward and downward phases. These phases typically denote trends or changes in market momentum.

2. **Pattern Recognition**: Clustering helps in recognizing patterns indicating potential upward or downward movements. For instance, clusters with high RSI and low CCI might suggest an upward phase, while clusters with low RSI and high CCI might indicate a downward phase.

3. **Shift Detection**: Traders monitor shifts between clusters to detect changes in market phases. A shift from a cluster representing downward movement to one indicating upward movement signals a potential change in market direction and vice versa.

4. **Identification of Pivots**: When combined with other indicators around support and resistance zones, traders can use K-means clustering to identify specific points for potential pivot levels. These pivot levels are crucial as they represent potential turning points in the market direction.

K-means clustering assists traders in identifying and understanding shifts between upward and downward phases in the market, enabling them to make informed assessments of market dynamics and pinpoint potential pivot levels when used alongside other indicators.
# **Algorithm Description**
The K-Means algorithm is a clustering technique used in machine learning to partition a dataset into distinct groups, or clusters, based on similarity. It works by iteratively assigning data points to the nearest cluster centroid and then updating the centroids to the mean of the data points assigned to each cluster. This process continues until the centroids no longer change significantly or a specified number of iterations is reached. The result is a set of clusters where data points within the same cluster are more similar to each other than to those in other clusters, enabling pattern recognition and data segmentation for various analytical tasks.

### **K-means Distance Metrics**

**1. Euclidean Distance**

- Simplicity and Intuitiveness: Euclidean distance is straightforward and easy to understand. It measures the straight-line distance between two points in a multidimensional space, which aligns with our intuitive understanding of distance in Euclidean geometry.

- Euclidean Distance = $\sqrt{{(x_2 - x_1)^2 + (y_2 - y_1)^2 + \ldots + (z_2 - z_1)^2}}$

**2. Lorentzian Distance**

- Suitable for Non-Euclidean Spaces: The Lorentzian distance is particularly useful in non-Euclidean spaces, such as hyperbolic geometry or space time in physics. Unlike the Euclidean distance, which assumes a flat geometry, the Lorentzian distance accounts for the curvature or hyperbolic nature of the space. It allows for accurate distance calculations in these specialized spaces.

- Lorentzian Distance = $\log(1 + |x_2 - x_1| + |y_2 - y_1| + \ldots + |z_2 - z_1|)$

# User Inputs

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/input_phase_shift_2.JPG" 
        width="600"
        height="400"  />
</p>

### **train bar amount**
- The amount of training data to estimate the clusters on.  Since most of this data are stationary, our main concern here is to include enough types of 
 markets in the data.  Sideways markets, major down trends and uptrends.  Usually selecting more training data is better.

### **distance type**
- This setting is the method used for the distance metric to each cluster.  The user can choose between Lorentzian distance or between Euclidean 
  distance.  It is the developers preference for Euclidean distance, however the user can try both to see if the algorithm detects price changes quicker.

### **show testing**
- When set to yes, this will produce a vertical green dotted line on the chart labeled "TEST START".  All data before this line was used to train the K 
  means model and all data after this shows how the classifier for phase shifts works in real time.  

### **rsi lookback**
- This is the input for the RSI (relative Strength index) indicator.  A good setting for this is 20.

### **cci lookback**
- This is the input for the CCI (Commodity Channel Index) indicator.  A good setting for this is 20.

### **adx lookback**
- This is the input for the ADX (Average Directional Index) indicator. A good setting for this is 20.

### **z norm**
- Normalize inputs to a z score with the lookback length in the amount of each indicators lookback.

### **centroid policy**
- The user can choose from *Policy_1* or *Policy_2*.  To select the correct one, the user wants to choose one and look at the resulting output in the 
  chart to the desired colors.  Typically, the user would want to choose once policy and align green classification bars with uptrends and red 
  classification bars with downtrend.

# *Chart Settings*

# *Chart Settings*

Implementing this algorithm requires a lot of computational power.  Load times could take awhile and there is a minimum of certain chart settings that are needed.  This section will identify settings to reduce errors and how to resolve them when they appear.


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
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/bar_error_phase.JPG" 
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

![](https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/bar_error_phase.JPG)\
Then the user must increase the bar number or reduce the training amount.  This error can be overcome in the following ways:
+ The user can increase the training bar number by increasing the number of bar on the char by clicking on the time frame setup and increasing the time interval. See below:
<p align="center">
<img src="https://github.com/bigworm32/ThinkLogic-AI/blob/main/images/chart_setting_1.png" 
        width="1200" 
        height="400" />
</p>
<p align="center">
<img src="https://github.com/bigworm32/ThinkLogic-AI/blob/main/images/chart_setting_2.png" 
        width="400" 
        height="600" />
</p>

+ The user can also just decrease the train number in user settings.

# **Usage**

### Step 1: Settings Preparation
1. **User Input for Cluster Colors**:
   - The user specifies which color corresponds to the up (uptrend) cluster and which color corresponds to the down (downtrend) cluster.
   - To do this the user will open the settings and scroll down to centroid policy.  The user will toggle between policy_1 and policy_2 to align the c 
     correct color with what price is doing.

### Step 2: Instructions on Usage
1. **Usage Instructions**:
   - **Going Long on a Phase Switch to Green**:
     - When the cluster switches to green (uptrend), it indicates an upward phase in the market.
     - Traders may consider opening long positions or maintaining existing long positions during this phase.
     - Green clusters suggest increasing prices, reflecting a potential opportunity for profit in long trades.
     - Additionally, confirm the green cluster alignment with support levels for added confirmation before entering long positions.
   
   - **Going Short on a Phase Switch to Red**:
     - Conversely, when the cluster switches to red (downtrend), it signals a downward phase in the market.
     - Traders may contemplate opening short positions or closing existing long positions during this phase.
     - Red clusters signify decreasing prices, indicating a potential opportunity for profit in short trades.
     - Moreover, confirm the red cluster alignment with resistance levels for further validation before entering short positions.

## Examples

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/use_phase_1.png" 
        width="1000" 
        height="800" />
</p>
<p align="center">

**Example 1**

In this example the trader would enter at the yellow arrow on a phase change inside the support and resistance cluster zone.  A stop would be placed at the bottom of the cluster with a target above to the next cluster.



<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/use_phase_2_tgt.png" 
        width="600" 
        height="1000" />
</p>
<p align="center">



**Example 2**

In this example there are a few trades one can do however we point out one in particular for /ES futures on the 5 minute chart.  The trader could have taken a short entry at the yellow arrow where a phase shift occurs at the bottom of a support cluster.  A stop could be placed at the red arrow or a stop could be placed at the cluster center.  This picture gives the trader 3 clear targets to exit or to drag a stop.


