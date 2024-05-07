# *Description*

Grail Chaser is the first correctly coded machine learning indicator in ThinkScript, revolutionizing the financial trading tools landscape with its advanced use of the k-means clustering algorithm. This tool stands out by operating without the biases typically associated with preset rules and assumptions found in traditional tools, thanks to its training on normalized data. This approach enables it to interpret market conditions based purely on the intrinsic patterns of the data.

Offering exceptional customization, Grail Chaser allows users to select from 20 different technical indicators and up to three for clustering, resulting in 1,140 unique combinations. Additionally, users can tailor the clustering further by choosing the distance metric used in calculations, with options including either Euclidean or Lorentzian distance. This choice provides further adaptability, ensuring that the clustering algorithm matches the specific nature of the data and the user’s analytical preferences effectively.

The tool's emphasis on true out-of-sample performance during backtesting is crucial for validating the effectiveness of the trading signals it generates. This process offers a realistic assessment of how these signals would perform in actual trading scenarios, building trust in their reliability and effectiveness for future market conditions.

With its innovative, comprehensive, and unbiased approach, Grail Chaser sets itself apart, offering traders a sophisticated, adaptable, and reliable tool for making informed trading decisions.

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




