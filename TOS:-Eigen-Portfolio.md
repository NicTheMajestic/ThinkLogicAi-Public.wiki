# *Description*
Introducing the very first accurately coded machine learning code in ThinkScript! This groundbreaking tool, known as eigen portfolios, offers a simple yet powerful way for non-technical folks to understand their portfolio diversification. Imagine it as a sort of compass guiding you through the complexities of investing.

Eigen portfolios, derived through eigenvector decomposition of either a covariance or correlation matrix of asset returns, represent a machine learning approach to diversification in finance and investment analysis.

When using a covariance matrix, eigen portfolios offer unique combinations of assets weighted according to the eigenvectors obtained from the decomposition. Similarly, with a correlation matrix, eigen portfolios are constructed to capture distinct sources of variation in asset returns, but normalized to ensure consistency across different scales of returns.

Regardless of the matrix used, eigen portfolios provide several advantages:

1. **Diversification**: Eigen portfolios efficiently capture the primary sources of variation in the original asset universe, thereby offering diversification benefits without necessitating a large number of individual assets.

2. **Factor Exposure Identification**: This approach facilitates the identification of underlying factors driving returns in the portfolio, thereby aiding in portfolio construction and risk management strategies.

3. **Efficient Frontier Exploration**: Eigen portfolios enable investors to explore the efficient frontier more effectively, helping them understand the trade-offs between risk and return in their portfolio allocations.

In essence, eigen portfolios represent a sophisticated machine learning technique applied to portfolio optimization, contributing to improved risk-adjusted returns and portfolio management strategies through enhanced diversification.

# *User Settings*

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_in_1.JPG" 
        width="400" 
        height="500" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/ep_in_2.JPG" 
        width="400" 
        height="500" />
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


