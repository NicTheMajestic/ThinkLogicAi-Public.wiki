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

