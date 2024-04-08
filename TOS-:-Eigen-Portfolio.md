# *Description*

In modern portfolio theory, the utilization of advanced mathematical concepts like eigenvectors has become increasingly prevalent for optimizing investment strategies. Eigenvectors, particularly within the context of covariance matrices, offer valuable insights into the underlying structure of asset returns. One prominent algorithm leverages these eigenvectors to dynamically rotate portfolio weights between the first and second eigenvectors, each associated with distinct characteristics in the market. The first eigenvector, often linked with the most variance and indicative of the market's direction, serves as a crucial guide for initial portfolio allocation. However, the algorithm's pivot towards the second eigenvector proves advantageous due to the orthogonality between these vectors, allowing for the theoretical allocation to non-market correlated assets. This approach not only aims to capture significant market movements but also seeks to enhance diversification by allocating to assets less influenced by overall market trends.

# *Algorithm Description*

The algorithm begins by prompting the user to choose between analyzing the covariance or correlation matrix, which serves as the foundation for subsequent calculations. If the user opts for the covariance matrix, the algorithm proceeds to compute it from the historical price data of the four stocks. Conversely, if the user selects the correlation matrix, the algorithm normalizes the covariance matrix to represent the correlation between the stocks.

Following the matrix determination, the algorithm employs power iteration to derive the first eigenvector and its associated eigenvalue. This iterative process converges to the dominant eigenvector, which signifies the primary direction of variance in the data. Subsequently, the algorithm utilizes the deflation method to calculate the second eigenvector. By subtracting the contribution of the first eigenvector from the matrix and applying power iteration to the modified matrix, the algorithm determines the second eigenvector.

Both eigenvectors undergo normalization to ensure unit length, effectively transforming them into weightings for each stock in the portfolio. With these weightings established, the algorithm proceeds to compute the cumulative return line for the portfolio. This entails multiplying the returns of each stock by its corresponding weight and summing the results over time.

Moreover, the user is given the opportunity to select the eigenvector for portfolio allocation based on its performance using either a modified Sharpe ratio or overall mean return. The algorithm calculates the performance metrics for portfolios constructed using each eigenvector and selects the one with the better performance according to the user's choice of metric. Subsequently, the algorithm allocates the entire portfolio to the chosen eigenvector, ensuring that the absolute weighting sums to one.

By incorporating the user's choice of matrix analysis, eigenvector selection based on portfolio performance, and weighting strategy, the algorithm provides flexibility in portfolio optimization, catering to varying investment preferences and objectives.

Below is an example of what eigenvectors are.  Principal components is just the data projected onto eigenvectors.  Below, we can see that the first eigenvector (PC 1) shows this vector has the most variance.  The second Eigenvector (PC 2) is orthogonal to the second vector and shows the second most variance.

</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/pca_explain.png" 
        width="800" 
        height="400" />
</p>

# *User Inputs*

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/eigen_input_1.JPG" 
        width="400" 
        height="1000" />
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/input_eigen_2.JPG" 
        width="600" 
        height="250" />
</p>

