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
### *Total Variance Explained*
We use this cut off to give a ranking to the investment portfolio.  This relates to how many eigenvectors (risk factors) it takes to explain this amount of variance.  The default of 75% is the preferred method.

# *Chart Settings*
This algorithm was built for higher time frames (daily bars).  Implementing this algorithm requires a lot of computational power.  Load times could take awhile and there is a minimum of certain chart settings that are needed.  


# *Usage*

To use this algorithm for diversification of a portfolio, we focus on 3 main tasks.  Diversification rank, eigenvector loading weight, and weight direction on the first vector.  Before we focus on these 3 main tasks, we need to understand what each eigenvector represents and why this method of diversification is preferable.

### **Eigen Portfolios**
In eigen portfolio analysis, each eigenvector is numbered in descending order based on the variance it contributes to the overall variance explained. This numbering reflects the extent to which each eigenvector captures the variability present in the dataset. Eigenvectors are treated as different risk factors, and by numbering them according to their variance contribution, we gain insight into the relative importance of each risk factor within the portfolio's risk profile.

Each risk factor, represented by an eigenvector in our portfolio, encapsulates a certain aspect of risk. However, precisely defining each risk factor beyond the first eigenvector can be challenging. Typically, the first eigenvector is associated with market risk and correlates strongly with overall market movements. Subsequent eigenvectors represent additional risk factors, but their specific nature is less clear. Despite this ambiguity, it's crucial to note that each eigenvector is uncorrelated with another, meaning they capture distinct sources of risk. This independence ensures that each risk factor contributes uniquely to the portfolio's overall risk profile, providing a comprehensive perspective on diversification.

### **Diversification Rank**
In our analysis, we examine how many eigenvectors (risk factors) are required to explain a user-defined amount of variance, typically around 75%. This metric serves as a gauge for portfolio diversification, as it indicates the extent to which the portfolio's risk is spread across multiple sources. A portfolio that requires more eigenvectors to explain the same amount of variance is considered more diversified because its assets are not predominantly explained by a single risk factor. By prioritizing assets that contribute to diversification across multiple eigenvectors, investors can construct portfolios that are better insulated against specific market movements and better positioned to weather a variety of economic conditions.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/tv/cum_var_1.JPG" 
        width="800" 
        height="300" />
</p>

Here we explain this chart:

***Eigenvalues***
These are the individual eigenvalues for each eigenvector.  A larger eigenvalue indicates that this eigenvector has more variance.

***Variability***
These show how much variance that individual eigenvector contributes to the overall variance for the entire portfolio.

***Cumulative***
This is used in ranking.  We cumulate the variability on each eigenvector and when this number is greater than or equal to the user defined variance explained, this cell will be red. 

***Diversification Rank***
How many eigenvectors it takes to explain the user defined variance cut off.  A higher rank indicates a more diversified portfolio.

***Normalized Diversification Rank***
This just normalizes the rank to total assets (eigenvectors).  So in our example here this is 2/11 which is used in portfolio comparisons to other portfolios which contain more or less assets.

The above example indicates a rank of 2 and a normalized rank of 18.2 indicating a portfolio that is not well diversified.  To diversify this portfolio we would want to add assets or change them with a goal of getting our diversification rank up.


### **First Eigenvector Loadings**
Factor loadings are commonly interpreted as correlations to each eigenvector in eigen portfolio analysis. These loadings quantify the extent to which each asset contributes to the risk captured by a particular eigenvector. A high factor loading indicates a strong correlation between the asset's returns and the movements captured by the corresponding eigenvector, while a low loading suggests a weaker correlation. By viewing factor loadings as correlations, investors can assess how individual assets align with different sources of risk in the portfolio. This understanding helps in portfolio construction and risk management by identifying assets that may contribute more or less to specific risk factors.

Below is a few charts that show the eigenvector matrix.  We explain how to interpret it here:

***Light Green cell**
A light green cell indicates a positive weight loading. Weight are seen as how that stock (the row name) relates to that eigenvector (the column its in).  A large positive number indicates a strong positive relationship with that risk factor (eigen vector)

***Light Red Cell**
similar to the light green cell except inverse.

***Dark Green Cell***
Dark green cells can be positive or negative (just look at the number).  Dark green cells indicate which risk factor (eigenvector) the stock has a highest absolute loading on.  For example in the picture below XLY (first row) has a highest absolute loading on the 3rd eigenvector.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/tv/ev_mat.JPG" 
        width="500" 
        height="800" />
</p>



Above is an example of a portfolio of 11 sector ETF's.  we can see that all of the weights are positive on the first eigenvector are positive, with The last stock being the smallest weight.  We would interpret this as all of the assets have a positive correlation with the first eigenvector.  This would indicate that all of these assets typically move in positive relationship with the market given that the first eigenvector represents market variance.  

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/tv/inv_port.JPG" 
        width="500" 
        height="800" />
</p>



In this example above we have switched the last stock with an inverse ETF.  We can see that the label switches to a negative weight loading indicating that it moves inverse to the first eigenvector.  When constructing portfolios we typically don't want to see one of our stocks moving inverse to the market but this can be up to the investor depending on if they would like to be long or short in their portfolios.

### **Maximum Eigenvector Loadings**

In the final stage of eigen portfolio construction, we focus on each asset's highest loading across different risk vectors. By identifying the risk vector with the highest loading for each asset, we gain insight into how that asset responds to specific sources of risk. For instance, if an asset has a relatively small weight vector on the first eigenvector (representing market risk) compared to other assets but exhibits a higher loading on another factor, it suggests that the asset may not move significantly with the market but could experience larger movements during events affecting other sources of risk, such as a market downturn.

Additionally, we examine the direction of weights on the other significant eigenvectors (risk factors) to understand how assets move in response to these factors. Analyzing these directions provides further clarity on how assets behave in relation to specific risk factors beyond market movements. This comprehensive assessment enables investors to construct eigen portfolios that are tailored to their risk preferences and investment objectives, effectively managing exposure to various sources of risk while optimizing portfolio performance.

Below we analyze the portfolio of 5 stocks listed above.  Using the prior analysis we see the diversification Rank here is 3 indicating that to explain 75% of portfolio variance of risk factors we need the first 3 eigenvectors.  The first thing we notice is that the maximum absolute value of the last stock is on the second risk factor but also is similar to the third risk factor with both around .68 and only .09 on the first risk factor.  This would imply that this stock doesn't increase very high with the overall market variance however during times of market stress (this will be explained next) for the second and third vectors, that investors move into this. 

We can see that in the second vector stock 2 and stock 3 move move inverse to this risk factor where as stock 1 and 4 move up.  One could infer about this that this vector could represent a downturn in these sectors while there is a moderate increase in the the other two sectors with a flight to safety in the last stock.  

The third risk vector we can see that this appears to be a drop in stock 1 and 4 (which happen to be the same sector)  and moderate gains in stock 2 and 3 with a flight to safety in stock 5.  For this portfolio we would determine that there are some risk exposures here that the portfolio is exposed to but overall has some good diversity.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/full_port.JPG" 
        width="600" 
        height="150" />
</p> 
<p align="center">
NOTE: Row 1 is eigenvector 1, row 2 is eigenvector 2, and row 3 is eigenvector 3.  Each column represents a stock. 
</p>
