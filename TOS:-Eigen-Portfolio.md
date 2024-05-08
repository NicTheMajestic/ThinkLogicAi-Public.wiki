# *Description*
Introducing the very first accurately coded machine learning code in ThinkScript! This groundbreaking tool, known as eigen portfolios, offers a simple yet powerful way for non-technical folks to understand their portfolio diversification. Imagine it as a sort of compass guiding you through the complexities of investing.

Eigen portfolios, derived through eigenvector decomposition of either a covariance or correlation matrix of asset returns, represent a machine learning approach to diversification in finance and investment analysis.

When using a covariance matrix, eigen portfolios offer unique combinations of assets weighted according to the eigenvectors obtained from the decomposition. Similarly, with a correlation matrix, eigen portfolios are constructed to capture distinct sources of variation in asset returns, but normalized to ensure consistency across different scales of returns.

Regardless of the matrix used, eigen portfolios provide several advantages:

1. **Diversification**: Eigen portfolios efficiently capture the primary sources of variation in the original asset universe, thereby offering diversification benefits without necessitating a large number of individual assets.

2. **Factor Exposure Identification**: This approach facilitates the identification of underlying factors driving returns in the portfolio, thereby aiding in portfolio construction and risk management strategies.

3. **Efficient Frontier Exploration**: Eigen portfolios enable investors to explore the efficient frontier more effectively, helping them understand the trade-offs between risk and return in their portfolio allocations.

In essence, eigen portfolios represent a sophisticated machine learning technique applied to portfolio optimization, contributing to improved risk-adjusted returns and portfolio management strategies through enhanced diversification.

# *Algorithm Description*

The algorithm begins by prompting the user to choose between analyzing the covariance or correlation matrix, which serves as the foundation for subsequent calculations. If the user opts for the covariance matrix, the algorithm proceeds to compute it from the historical price data of the four stocks. Conversely, if the user selects the correlation matrix, the algorithm normalizes the covariance matrix to represent the correlation between the stocks.

Following the matrix determination, the algorithm employs power iteration to derive the first eigenvector and its associated eigenvalue. This iterative process converges to the dominant eigenvector, which signifies the primary direction of variance in the data. Subsequently, the algorithm utilizes the deflation method to calculate the second eigenvector. By subtracting the contribution of the first eigenvector from the matrix and applying power iteration to the modified matrix, the algorithm determines the second eigenvector.

Both eigenvectors undergo normalization to ensure unit length, effectively transforming them into weightings for each stock in the portfolio. With these weightings established, the algorithm proceeds to compute the cumulative return line for the portfolio. This entails multiplying the returns of each stock by its corresponding weight and summing the results over time.

Moreover, the user is given the opportunity to select the eigenvector for portfolio allocation based on its performance using either a modified Sharpe ratio or overall mean return. The algorithm calculates the performance metrics for portfolios constructed using each eigenvector and selects the one with the better performance according to the user's choice of metric. Subsequently, the algorithm allocates the entire portfolio to the chosen eigenvector, ensuring that the absolute weighting sums to one.

By incorporating the user's choice of matrix analysis, eigenvector selection based on portfolio performance, and weighting strategy, the algorithm provides flexibility in portfolio optimization, catering to varying investment preferences and objectives.

Below is an example of what eigenvectors are.  Principal components is just the data projected onto eigenvectors.  Below, we can see that the first eigenvector (PC 1) shows this vector has the most variance.  The second Eigenvector (PC 2) is orthogonal to the first vector and shows the second most variance.

</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/pca_explain.png" 
        width="800" 
        height="400" />
</p>


# *User Settings*

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_in_1.JPG" 
        width="400" 
        height="500" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_in_2.JPG" 
        width="450" 
        height="450" />
</p>


### *Lookback*
The number of bars used as a lookback to calculate the covariance or correlation matrix used in estimating Eigenvectors.

### *Iterate*
Use default setting.  This is the number of iterations to use to calculate each eigenvectors.

### *Display Check*
This algorithm switches between different eigen portfolios to allocate capital to.  Display check will visually show which vector the optimized Eigen portfolio has allocated towards. Eigen portfolio 1 is green, 2 is magenta, and 3 is cyan.

### *Show Train Convergence*
will show two dotted lines on the chart where the algorithm starts and when the algorithm has converged. All data to the right of the converged dotted line is not used in calculating eigen vectors.

### *Optimize lookback*
the lookback used in choosing the vector for the optimized portfolio.

### *Relationship*
In PCA analysis, the choice between using covariance or correlation matrices has significant implications:

Covariance Matrix:

Calculates the covariance between variables, which measures how two variables change together.
Sensitive to the scale of the variables, meaning variables with larger magnitudes may dominate the analysis.
Useful when the scale and units of measurement for variables are consistent and meaningful.
May lead to biased results if variables have different units or scales.
Correlation Matrix:

Standardizes variables to have a mean of 0 and a standard deviation of 1, making them directly comparable regardless of scale.
Focuses solely on the linear relationship between variables, regardless of their magnitudes.
Less sensitive to outliers and extreme values compared to covariance.
Particularly useful when variables have different scales or units of measurement, as it ensures fair comparison.
Produces eigenvectors that reflect the direction and strength of linear relationships between variables, making them easier to interpret.
Especially suitable for financial data analysis, where variables like stock prices may vary widely in magnitude.
Overall, the choice between covariance and correlation matrices depends on the specific characteristics of the dataset and the goals of the analysis. Correlation matrices are often preferred in PCA analysis, particularly for financial data, due to their ability to standardize variables and provide interpretable results regardless of scale differences among variables.

The covariance matrix is preferred in PCA analysis when the scale and magnitude of variables are uniform and when the analysis does not require standardization for interpretability or comparison purposes. It's also suitable when the focus is on understanding the absolute magnitude of variability in the dataset.

### *Show Port 1*
Gives a plot on the chart that shows the Eigen portfolio 1 return line.

### *Show Port 2*
Gives a plot on the chart that shows the Eigen Portfolio 2 return line.

### *Show Port 3*
Gives a plot on the chart that shows the Eigen Portfolio 3 return line.

### *Show Optimal Port*
Gives a plot of the optimized portfolio return line.
 
### *Show even Wt Port*
Gives a plot of the evenly allocated return line.  This assumes equal cash allocated towards each asset.

### *Show Index*
Gives a plot of of the user defined input of "base" which is the index you want to compare returns and return line to.

### *Show todays return*
Shows a label with todays return on the optimized portfolio.

### *Cash*
Cash used in determining how many shares of each asset to buy.

### *Show allocate*
shows a label of how many shares to buy of each asset to match the return line for optimized returns.

### *Show stats*
Displays a label of the returns of optimized returns, even weight returns, index returns, and eigen portfolios 1,2,3.

### *Show first Vector*
gives a label of the first eigenvector that is normalized to percent.  This is informative because the first eigenvector contains the most variance and is considered to be the overall market direction.  A negative weight would indicate that asset moves inverse to the market.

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

When venturing into the realm of eigen portfolios, the initial step involves seeking out a well-diversified portfolio boasting a high rank, comprising assets with maximum loadings that aren't solely concentrated on the first eigenvector. This critical endeavor is elucidated through the PCA Diversifier program.

Within this framework, eigenvectors take center stage, representing distinct risk factors that are uncorrelated with one another. While the first eigenvector typically correlates with market variance, determining the nature of the subsequent risk factors proves to be more elusive. For a comprehensive understanding of this phenomenon, I recommend delving into the details provided within the PCA Diversifier algorithm [Located here](https://github.com/NicTheMajestic/ThinkLogicAi-Public/wiki/TOS:-PCA-Diversification).

In the algorithm's foundation lies the estimation of eigen portfolios 1 through 5, each vector meticulously normalized within its respective eigenvector, ensuring that the absolute weights sum to 1. Although we normalize the absolute value of weights to sum to 1, each individual weight can be positive or negative, indicating that we can be long or short an asset. This normalization enables the straightforward multiplication of each weight by cash to ascertain the total allocation towards that asset for the specific risk factor under consideration. 

Moving forward through each bar, the algorithm proceeds to estimate cumulative returns for each eigen portfolio alongside an optimized portfolio. This optimized portfolio is the product of a proprietary algorithm, strategically selecting between which portfolio to be fully allocated in, thereby maximizing the potential for returns while minimizing risk exposure.

In the long run, markets exhibit a tendency to trend upwards, leading to a scenario where, most of the time, our allocation will lean towards eigenvector 1, given its strong correlation with market moves. However, there are instances when markets are influenced by different risk factors, as detailed further in the PCA Diversifier algorithm. Examples of such risk factors include jumps in energy prices causing a decline in the stock market, spikes in interest rates impacting tech stocks (many of which are financed through debt), or black swan events like a bank failure affecting the financial sector. The essence of this method's potency lies in its allocation towards uncorrelated risk factors or eigenvectors. This strategic allocation provides insulation against market events, allowing us to switch to an uncorrelated risk vector when significant risk is detected. It's crucial to note that this strategy does not entail a move inversely correlated to the market, as that would imply a negative correlation.

The following is the steps in using this algorithm:

1) **Use PCA Diversifier**:
   - Begin by employing the PCA Diversifier algorithm and this is explained more [here](https://github.com/NicTheMajestic/ThinkLogicAi-Public/wiki/TOS:-PCA-Diversification)
   - Ensure that the resulting portfolio has a high rank (3 is the minimum) and that all the loadings are optimized as outlined in the PCA Diversifier algorithm.

2) **Enter Stock Tickers**:
   - Once a high-rank portfolio with optimized loadings is obtained, enter the stock tickers into the eigen portfolio algorithm.
   - Users can adjust settings, primarily focusing on the relationship input, lookback input, and the optimization method.

   - The relationship input can be toggled between covariance and correlation. The difference and uses for each are explained in the user input section. In essence, if the variance in each asset is similar and none dominates completely, covariance could be more optimal. On the other hand, correlation normalizes the relationships and focuses on the overall linear relationship. This might be optimal if one asset has too much variance.

Below is an example showcasing an event-weighted vector, the optimal portfolio, and the index. The first two pictures show the performance of the algorithm and the last picture shows that the optimization algorithm is switching between vectors when allocating all cash to one risk vector (eigen portfolio).  The user can try tweaking parameters to estimate performance.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/eg_port_optimal.png" 
        width="1000" 
        height="400" />
</p>/

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_label.JPG" 
        width="800" 
        height="100" />
</p>

<p align="center">

<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_vec_choose.JPG" 
        width="1000" 
        height="400" />
</p>

# *Additional Comments*
This algorithm attempts to choose the optimal weighting for a portfolio of assets.  The optimal chosen weighting switches between different allocations of weighting base on a risk factors performance.   This may or may not be the optimal method when choosing a risk vector to weight on.  We are currently researching other methods, as there is not much literature on this at the moment.



