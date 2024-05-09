# *Description*

Introducing the very first accurately coded machine learning code in ThinkScript! This groundbreaking tool, known as PCA Diversification, offers a simple yet powerful way for non-technical folks to understand their portfolio diversification. Imagine it as a sort of compass guiding you through the complexities of investing.

So, what is PCA Diversification? it's like a map that shows you how different stocks in your portfolio move together. This map is created by analyzing historical data using a technique called principal component analysis, or PCA for short. Through this analysis, PCA Diversification reveal which stocks share similar risk exposures – think of it as identifying which stocks tend to rise and fall together.

Why is this important? Well, it helps you see if you've put all your eggs in one basket, so to speak. If many of your stocks move in sync, your portfolio might be vulnerable to big losses if something goes wrong in that particular market. But with PCA Diversification, you can spot these risks early and make adjustments to spread your investments more wisely.

What's really exciting about PCA Diversification is that they're different and more advanced than traditional diversification methods. See, when people talk about diversifying to reduce risk, they often mean spreading investments across different sectors or choosing stocks with different betas. But here's the catch – even with these methods, you could still be exposed to the same underlying risk. Eigen portfolios take it a step further by uncovering those hidden connections between stocks, helping you diversify in a more meaningful and effective way.

In a nutshell, this new machine learning code in Thinkscript is like having a smart advisor by your side, showing you how well diversified your portfolio is and which stocks might be marching to the same beat. It's a game-changer for investors of all levels, offering clarity and confidence in your investment decisions.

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
<img src="
https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/eigen_div_in_1.JPG" 
        width="550" 
        height="600" />
</p>

### **lookback**
The bar amount to train on.  This is the amount of bars the covariance or correlation matrix will train on.

### **Iterate**
the amount of bars needed to compute each eigenvectors.  Leave on default setting.

### **Minimum Variance**

Eigenvectors in PCA analysis are ordered based on how much variance they explain in the data. The first eigenvector explains the most variance, followed by the second eigenvector, and so on. In the context of stocks, this ordering is significant because the first eigenvector often aligns with the overall market movement.  As you add each eigenvectors variance to the one before it you will have a cumulative variance.  This user input defines the minimum amount  of variance to explain your portfolio which will be used to explain the rank of your diversification.  Many researches suggest 75% explanation in variance from eigenvectors is optimal.

### **Show train Convergence**
This will place a dotted vertical line on the chart when the algorithm starts and a dotted line stating when the algorithm has converged.  All data after "Algo Converged" is not used in calculating eigenvectors.

### **Show eigen cum var**
This shows the cumulative eigenvector variance for each eigenvector 1 through 5.

### **Show Vector 1**
Shows a label for each stocks weighting according to eigenvector 1 (Most variance).  It will show in the format by [Stock ticker: 1 = wt] where n is the row number and 1 is the first column.  Remember this matrix has 5 rows, one for each stock and 5 columns,  1 for each eigenvector.  Wt is the loading for this stock exposure to that eigenvector or what can be referred to as risk vector.  A negative weighting would indicate a negative relationship to that eigenvector (or risk vector).  So, since this is eigenvector 1 and eigenvector 1 represents the overall market variance, a negative weight would indicate an inverse relationship with the overall market variance.

### **Show Vector 2**
Shows a label for each stocks weighting according to eigenvector 1 (Most variance).  It will show in the format by [Stock ticker: 2 = wt] where n is the row number and 1 is the first column.  Remember this matrix has 5 rows, one for each stock and 5 columns,  1 for each eigenvector.  Wt is the loading for this stock exposure to that eigenvector or what can be referred to as risk vector.  A negative weighting would indicate a negative relationship to that eigenvector (or risk vector).  

### **Show Vector 3**
Shows a label for each stocks weighting according to eigenvector 1 (Most variance).  It will show in the format by [Stock ticker: 3 = wt] where n is the row number and 1 is the first column.  Remember this matrix has 5 rows, one for each stock and 5 columns,  1 for each eigenvector.  Wt is the loading for this stock exposure to that eigenvector or what can be referred to as risk vector.  A negative weighting would indicate a negative relationship to that eigenvector (or risk vector). 

### **Show Vector 4**
Shows a label for each stocks weighting according to eigenvector 1 (Most variance).  It will show in the format by [Stock ticker: 4 = wt] where n is the row number and 1 is the first column.  Remember this matrix has 5 rows, one for each stock and 5 columns,  1 for each eigenvector.  Wt is the loading for this stock exposure to that eigenvector or what can be referred to as risk vector.  A negative weighting would indicate a negative relationship to that eigenvector (or risk vector). 

### **Show Vector 5**
Shows a label for each stocks weighting according to eigenvector 1 (Most variance).  It will show in the format by [Stock ticker: 5 = wt] where n is the row number and 1 is the first column.  Remember this matrix has 5 rows, one for each stock and 5 columns,  1 for each eigenvector.  Wt is the loading for this stock exposure to that eigenvector or what can be referred to as risk vector.  A negative weighting would indicate a negative relationship to that eigenvector (or risk vector). 

### **Relationship**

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

To use this algorithm for diversification of a portfolio, we focus on 3 main tasks.  Diversification rank, eigenvector loading weight, and weight direction on the first vector.  Before we focus on these 3 main tasks, we need to understand what each eigenvector represents and why this method of diversification is preferable.

### **Eigen Portfolios**
In eigen portfolio analysis, each eigenvector is numbered in descending order based on the variance it contributes to the overall variance explained. This numbering reflects the extent to which each eigenvector captures the variability present in the dataset. Eigenvectors are treated as different risk factors, and by numbering them according to their variance contribution, we gain insight into the relative importance of each risk factor within the portfolio's risk profile.

Each risk factor, represented by an eigenvector in our portfolio, encapsulates a certain aspect of risk. However, precisely defining each risk factor beyond the first eigenvector can be challenging. Typically, the first eigenvector is associated with market risk and correlates strongly with overall market movements. Subsequent eigenvectors represent additional risk factors, but their specific nature is less clear. Despite this ambiguity, it's crucial to note that each eigenvector is uncorrelated with another, meaning they capture distinct sources of risk. This independence ensures that each risk factor contributes uniquely to the portfolio's overall risk profile, providing a comprehensive perspective on diversification.

### **Diversification Rank**
In our analysis, we examine how many eigenvectors (risk factors) are required to explain a user-defined amount of variance, typically around 75%. This metric serves as a gauge for portfolio diversification, as it indicates the extent to which the portfolio's risk is spread across multiple sources. A portfolio that requires more eigenvectors to explain the same amount of variance is considered more diversified because its assets are not predominantly explained by a single risk factor. By prioritizing assets that contribute to diversification across multiple eigenvectors, investors can construct portfolios that are better insulated against specific market movements and better positioned to weather a variety of economic conditions.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/pca_div_port_1.png" 
        width="400" 
        height="50" />
</p>

The image above shows the label of a portfolio of 5 assets consisting of bank stocks, tech stocks, energy stocks, and precious metals.  We can see the rank is 3, which indicates it takes 3 eigenvectors to explain at least 75% of the overall portfolio risk variance.  When we look at constructing different portfolios this is the first thing to look at.  A normalized rank is a way to compare this portfolio to other portfolios with more assets (Currently we only support a 5 asset portfolio).


### **First Eigenvector Loadings**
Factor loadings are commonly interpreted as correlations to each eigenvector in eigen portfolio analysis. These loadings quantify the extent to which each asset contributes to the risk captured by a particular eigenvector. A high factor loading indicates a strong correlation between the asset's returns and the movements captured by the corresponding eigenvector, while a low loading suggests a weaker correlation. By viewing factor loadings as correlations, investors can assess how individual assets align with different sources of risk in the portfolio. This understanding helps in portfolio construction and risk management by identifying assets that may contribute more or less to specific risk factors.

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/div_port_1_green.png" 
        width="500" 
        height="50" />
</p>
<p align="center">
NOTE: Symbol: 1 = wt would be read as the correlation of this symbol with the first eigen vector.  
</p>



Above is an example of a portfolio of 5 assets.  we can see that all of the weights are positive, with The last stock being the smallest weight.  We would interpret this as all of the assets have a positive correlation with the first eigenvector.  This would indicate that all of these assets typically move in positive relationship with the market given that the first eigenvector represents market variance.  

<p align="center">
<img src="https://github.com/NicTheMajestic/ThinkLogicAi-Public/blob/main/port_1_inv.png" 
        width="500" 
        height="50" />
</p>
<p align="center">
NOTE: Symbol: 1 = wt would be read as the correlation of this symbol with the first eigen vector.  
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

# *Additional Comments*
This algorithm is currently only for a basket of 5 assets.  Anymore additional assets may be possible to calculate the eigenvectors however TOS is slow when calculating them.  We could add more stocks in the future depending on the demand.
