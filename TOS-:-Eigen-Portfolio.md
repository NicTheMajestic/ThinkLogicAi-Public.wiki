# *Description*

In modern portfolio theory, the utilization of advanced mathematical concepts like eigenvectors has become increasingly prevalent for optimizing investment strategies. Eigenvectors, particularly within the context of covariance matrices, offer valuable insights into the underlying structure of asset returns. One prominent algorithm leverages these eigenvectors to dynamically rotate portfolio weights between the first and second eigenvectors, each associated with distinct characteristics in the market. The first eigenvector, often linked with the most variance and indicative of the market's direction, serves as a crucial guide for initial portfolio allocation. However, the algorithm's pivot towards the second eigenvector proves advantageous due to the orthogonality between these vectors, allowing for the theoretical allocation to non-market correlated assets. This approach not only aims to capture significant market movements but also seeks to enhance diversification by allocating to assets less influenced by overall market trends.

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

# *User Inputs*

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/eigen_input_1.JPG" 
        width="700" 
        height="500" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/input_eigen_2.JPG" 
        width="500" 
        height="300" />
</p>

### *Lookback*
The amount of bars used to calculate the covariance/correlation matrix when computing the eigenvectors and eigenvalues.  

### *iterate*
The amount of iterations to compute eigenvectors.  This should be set to 20.

### *Show Vector*
Show the un-normalized eigenvectors, both 1 and 2, in the label.  The user does not need to use this, its more for developers.

### *Show Weighting*
If you are adjusting your portfolio weighting to eigen portfolio 1 or 2, then this needs to be set to yes.  The labels will appear for the weighting for each stock.

### *Eigen Rotate Length*
The lookback length when optimizing to choose between weighting on vector 1 or vector 2.

### *Show Mod Sharpe*
This will produce a label for eigen portfolio 1, 2, optimal, and the base index if set to yes.  The Sharpe ratio is a daily Sharpe ratio but does not use a risk free rate.  The user can use this to compare each portfolios.  (Note: TOS is slow at computing this algorithm so the portfolio mean and variance is is estimated on the portfolio return line and not the variances and covariances between each asset which should be standard.)

### *Show Vector Choice*
This will show a cloud on the chart when the optimal eigen portfolio switches from eigen portfolio 1 to number 2.  Green is the first eigen portfolio which is seen as directly correlated with the overall market movement.  A red cloud indicates eigen portfolio 2 weighting and this is seen as uncorrelated with the first eigen portfolio and uncorrelated with market movements.

### *Display Check*
This will display a label that shows if eigen vector 1 and eigenvector 2 are orthogonal.  The basic user does not need this however a developer or someone with deeper knowledge will want to ensure that both vectors are orthogonal to one another.

### *Plot Port 1*
Will plot the cumulative returns of eigen portfolio 1

### *Plot Port 2*
Will plot the cumulative returns of eigen portfolio 2

### *Plot Optimal*
plot the optimized eigen portfolio (an alternating weighting between eigen portfolio 1 and 2) cumulative returns.

### *Plot Idx*
plot the cumulative returns for the base index.

### *Optimize*
The optimization method which uses **Eigen Rotate Length** input lookback to optimize on.  The user can choose from these 3 methods:
+ **Mean Return**: 
Chooses the eigen portfolio with the highest average returns.

+ **Modified Sharpe**:
Chooses the eigen portfolio with the highest modified sharpe ratio.

+ **Cum Sum**:
Chooses the eigen portfolio with the highest cumulative returns.

### *Relationship*
The user can choose between covariance or correlation when computing the eigenvectors.  This is user preference however, covariance is the developers preference.

### *Ticker 1*
First stock ticker symbol.

### *Ticker 2*
Second stock ticker symbol.

### *Ticker 3*
Third stock ticker symbol.

### *Ticker 4*
Fourth stock ticker symbol.

### *BASE*
The base ticker symbol to compare your portfolio to.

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

# *Usage*



