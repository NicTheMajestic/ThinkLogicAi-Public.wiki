# *Description*
Introducing PCA Diversification in Tradeview! This groundbreaking tool, known as PCA Diversification, offers a simple yet powerful way for non-technical folks to understand their portfolio diversification. Imagine it as a sort of compass guiding you through the complexities of investing.

So, what is PCA Diversification? it's like a map that shows you how different stocks in your portfolio move together. This map is created by analyzing historical data using a technique called principal component analysis, or PCA for short. Through this analysis, PCA Diversification reveal which stocks share similar risk exposures – think of it as identifying which stocks tend to rise and fall together.

Why is this important? Well, it helps you see if you've put all your eggs in one basket, so to speak. If many of your stocks move in sync, your portfolio might be vulnerable to big losses if something goes wrong in that particular market. But with PCA Diversification, you can spot these risks early and make adjustments to spread your investments more wisely.

What's really exciting about PCA Diversification is that they're different and more advanced than traditional diversification methods. See, when people talk about diversifying to reduce risk, they often mean spreading investments across different sectors or choosing stocks with different betas. But here's the catch – even with these methods, you could still be exposed to the same underlying risk. Eigen portfolios take it a step further by uncovering those hidden connections between stocks, helping you diversify in a more meaningful and effective way.

In a nutshell, this new machine learning code in Tradeview is like having a smart advisor by your side, showing you how well diversified your portfolio is and which stocks might be marching to the same beat. It's a game-changer for investors of all levels, offering clarity and confidence in your investment decisions.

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
</p>
<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/tv/input.JPG" 
        width="450" 
        height="750" />
</p>

### *Symbol 1 through 11*
Input the Stock ticker symbol here for a total of 11 symbols.

### *The amount to train on*
The data to calculate the covariance or correlation matrix on.

### *Covariance or correlation*
In PCA analysis, the choice between using covariance or correlation matrices has significant implications:

**Covariance Matrix:**
 + Calculates the covariance between variables, which measures how two variables change together.
 + Sensitive to the scale of the variables, meaning variables with larger magnitudes may dominate the analysis.
 + Useful when the scale and units of measurement for variables are consistent and meaningful.
 + May lead to biased results if variables have different units or scales.

**Correlation Matrix:**
 + Standardizes variables to have a mean of 0 and a standard deviation of 1, making them directly comparable regardless of 
   scale.
 + Focuses solely on the linear relationship between variables, regardless of their magnitudes.
 + Less sensitive to outliers and extreme values compared to covariance.
 + Particularly useful when variables have different scales or units of measurement, as it ensures fair comparison.
 + Produces eigenvectors that reflect the direction and strength of linear relationships between variables, making them easier 
   to interpret.
 + Especially suitable for financial data analysis, where variables like stock prices may vary widely in magnitude.

Overall, the choice between covariance and correlation matrices depends on the specific characteristics of the dataset and the goals of the analysis. Correlation matrices are often preferred in PCA analysis, particularly for financial data, due to their ability to standardize variables and provide interpretable results regardless of scale differences among variables.

The covariance matrix is preferred in PCA analysis when the scale and magnitude of variables are uniform and when the analysis does not require standardization for interpretability or comparison purposes. It's also suitable when the focus is on understanding the absolute magnitude of variability in the dataset.

# *Chart Settings*
This algorithm was built for higher time frames (daily bars).  Implementing this algorithm requires a lot of computational power.  Load times could take awhile and there is a minimum of certain chart settings that are needed.  


