# *Description*

Grail Chaser is the first correctly coded machine learning indicator in ThinkScript, revolutionizing the financial trading tools landscape with its advanced use of the k-means clustering algorithm. This tool stands out by operating without the biases typically associated with preset rules and assumptions found in traditional tools, thanks to its training on normalized data. This approach enables it to interpret market conditions based purely on the intrinsic patterns of the data.

Offering exceptional customization, Grail Chaser allows users to select from 20 different technical indicators and up to three for clustering, resulting in 1,140 unique combinations. Additionally, users can tailor the clustering further by choosing the distance metric used in calculations, with options including either Euclidean or Lorentzian distance. This choice provides further adaptability, ensuring that the clustering algorithm matches the specific nature of the data and the user’s analytical preferences effectively.

The tool's emphasis on true out-of-sample performance during backtesting is crucial for validating the effectiveness of the trading signals it generates. This process offers a realistic assessment of how these signals would perform in actual trading scenarios, building trust in their reliability and effectiveness for future market conditions.

With its innovative, comprehensive, and unbiased approach, Grail Chaser sets itself apart, offering traders a sophisticated, adaptable, and reliable tool for making informed trading decisions.

# **Algorithm Description**
The K-Means algorithm is a clustering technique used in machine learning to partition a dataset into distinct groups, or clusters, based on similarity. It works by iteratively assigning data points to the nearest cluster centroid and then updating the centroids to the mean of the data points assigned to each cluster. This process continues until the centroids no longer change significantly or a specified number of iterations is reached. The result is a set of clusters where data points within the same cluster are more similar to each other than to those in other clusters, enabling pattern recognition and data segmentation for various analytical tasks.

### **K-means Distance Metrics**

**1. Euclidean Distance**

- Simplicity and Intuitiveness: Euclidean distance is straightforward and easy to understand. It measures the straight-line distance between two points in a multidimensional space, which aligns with our intuitive understanding of distance in Euclidean geometry.

- Euclidean Distance = $\sqrt{{(x_2 - x_1)^2 + (y_2 - y_1)^2 + \ldots + (z_2 - z_1)^2}}$

**2. Lorentzian Distance**

- Suitable for Non-Euclidean Spaces: The Lorentzian distance is particularly useful in non-Euclidean spaces, such as hyperbolic geometry or space time in physics. Unlike the Euclidean distance, which assumes a flat geometry, the Lorentzian distance accounts for the curvature or hyperbolic nature of the space. It allows for accurate distance calculations in these specialized spaces.

- Lorentzian Distance = $\log(1 + |x_2 - x_1| + |y_2 - y_1| + \ldots + |z_2 - z_1|)$


# *User Settings*
<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/inputs.png" 
        width="450" 
        height="600" />
</p>

### *Train Bar Amount*
The amount of bars needed to train the algorithm.  Cant exceed 2000 or an error will occur. 

### *Distance Type*
Choose between Euclidean or Lorentzian distance.  

### *Show Testing*
This will show a dotted vertical line that says "TEST START".  Everything after this line is out of sample and not used in training the K-means model.

### *Centroid Policy*
Choose between Policy 1 or Policy 2.  This is just to show which cluster is long and which one is short.  Align this with the profit line to ensure that the user chooses the policy that moves the profit line to green.  TOS is limited and has no use of vectors so that is why this part is manual.  
NOTE: The long cluster will always be teal and the short cluster will always be magenta.

### *Size per share*
The share size each trade.

### *Bias*
Depending on the frequency, the user might select to have bias or no bias.  All this means is that the trade will execute on the close of the bar (often right where the signal is) or the open on the next bar.  In backtesting This can leave to false hope if we set the bias to yes and the asset is illiquid.  If one thinks that execution is immediate then Bias can be set to yes otherwise set to no.

### *Z norm*
This uses a z score normalization for each input.

### *Signal One*
The user can choose from the following : RSI, CCI, ADX, AccelerationDecelerationOsc, AccumulationDistribution, AlphaJensen, AroonOscillator, ATR, BollingerPercentB, MesaSineWave, MesaLeadWave, MACD, Momentum, RangeIndicator, VolumeOsc,  WilliamsAD, StochasticFast, VolumeRateOfChange, linregband, VWAPspread.

### *Signal Two*
The user can choose from the following : RSI, CCI, ADX, AccelerationDecelerationOsc, AccumulationDistribution, AlphaJensen, AroonOscillator, ATR, BollingerPercentB, MesaSineWave, MesaLeadWave, MACD, Momentum, RangeIndicator, VolumeOsc,  WilliamsAD, StochasticFast, VolumeRateOfChange, linregband, VWAPspread.

### *Signal Three*
The user can choose from the following : RSI, CCI, ADX, AccelerationDecelerationOsc, AccumulationDistribution, AlphaJensen, AroonOscillator, ATR, BollingerPercentB, MesaSineWave, MesaLeadWave, MACD, Momentum, RangeIndicator, VolumeOsc,  WilliamsAD, StochasticFast, VolumeRateOfChange, linregband, VWAPspread.


### *Signal One Lookback*
lookback input to signal one.

### *Signal Two Lookback*
lookback input to signal Two.

### *Signal Three Lookback*
lookback input to signal three.

# *Chart Settings*
This algorithm was built for higher time frames (daily bars).  Implementing this algorithm requires a lot of computational power.  Load times could take awhile and there is a minimum of certain chart settings that are needed.  This section will identify settings to reduce errors and how to resolve them when they appear.


### **Chart Error (Exclamation Point)**:
   - Results from too many iterations due to a high lookback setting, causing the chart to fail to run or load properly.  This will appear as an 
     explanation point in the top left corner of the chart.  The error will read "Calculation involves too many historical bars..."

<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/chart_error.png" 
        width="600" 
        height="400" />
</p>

   - **Solution**: Resolve by decreasing the lookback parameter to enable the chart to run smoothly and load without errors.


### **Algorithm Error (Bar Requirement Label)**:
   - Arises from issues within the algorithm's logic or implementation, possibly leading to incorrect computations or unexpected behavior when processing 
     input data.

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

# *Usage*

1. **Load the Study into Strategies**:
   - Begin by integrating the K-means algorithm (referred to as the 'study') into your trading strategy system ('strategies'). This typically involves importing the necessary code or algorithm into your trading platform or analysis software.

2. **Load the Profit Line Code into Studies**:
   - Incorporate the profit line code, which likely represents the performance or the profitability of different clusters formed by the algorithm, into your studies for further analysis.

3. **Adjust Chart Settings**:
   - Choose between intraday or daily charts. Ensure that the chart has a sufficient number of bars to allow the algorithm to perform effectively. This depends on the nature of the data and the specifics of the trading strategy.

4. **Modify the Train Bar Amount**:
   - Adjust the number of bars used for training the algorithm to ensure there is enough out-of-sample data for validation. “Enough” data is subjective and should be determined based on what the trader believes is adequate to validate the strategy’s effectiveness.

5. **Select Technical Inputs**:
   - From the dropdown menu, select three technical indicators to be used by the algorithm. Adjust the lookback parameters for each signal to tailor the analysis to specific trading conditions or objectives.

6. **Set Z-Normalization to Yes**:
   - Enable Z-normalization (Z-norm) to standardize the input variables, which helps in dealing with different scales and improving the performance of the clustering algorithm.

7. **Keep Bias Setting to Yes**:
   - Initially set the bias to ‘Yes’ to observe how the strategy performs under these settings. Bias here could refer to adjusting the algorithm’s sensitivity or predisposition towards certain data patterns.

8. **Choose the Centroid Policy**:
   - Select a centroid policy between 1 and 2, where these options define which clusters are designated as 'long' (buy) and 'short' (sell). Choose the policy that results in a ‘green’ profit line on the indicator, indicating profitable trades for that cluster.

9. **Interpret Results and Make Adjustments**:
   - After running the algorithm and observing the results, users can tweak various parameters like the distance metric (e.g., switching between Lorentzian and Euclidean), the bias, and the combinations of technical inputs. There are a total of 1,140 combinations possible, offering extensive testing and optimization opportunities.

This process outlines a comprehensive approach to implementing a K-means clustering algorithm in a trading context, focusing on optimizing trading strategies based on historical data analysis and profit performance.

Below is an example of the strategy and the profit line study applied to Tesla on a daily chart.  For this strategy we do not show the technical indicators used (This is up for the user to explore), but we show the results with 
the distance metric is set to Euclidean and the cluster policy to 1.

<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/profit_line_grail.JPG" 
        width="1200" 
        height="600" />
</p>


Next we change the distance metric to Lorentzian and see how the results change.  As shown below, the entries and exits change slightly but not too much.

<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/profit_line_lor.JPG" 
        width="1200" 
        height="600" />
</p>

Finally, we show what happens when we switch the cluster policy from 1 to 2.  As you can see, the profit flips indicating that  we should use policy 1.

<p align="center">
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/grail_policy.JPG" 
        width="1200" 
        height="600" />
</p>

# *Additional Comments*
This is an experimental method where not alot of research is done in application of K-means and trading.  We have explored the use of 3 clusters in analyzing price action but further analysis is needed on individual clusters which is difficult in TOS.  These indicators appear to work well in environments that trend however the dominant policy occasionally switches when markets are in range.  This will be a next step in further analyzing where we either switch policies in in ranging environments or add a more informative indicator into the model.  

This indicator is also best used with a support and resistance indicator, which ThinklogicAI has developed.  Try using this with the Support and Resistance indicator we developed to maximize precision entries.










