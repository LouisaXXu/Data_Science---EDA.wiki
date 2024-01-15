1. What is EDA?<br>
refers to the critical process of performing initial investigations on data so as to discover patterns, to spot anomalies, to test hypothesis and to check assumptions with the help of summary statistics and graphical representations. Data Scientists and Analysts try to find different statistical graphs and other visualisation techniques. The following things are part of EDA: <br>
<n>- Get maximum insights from a dataset<br>
<n>- Uncover the underlying structure<br>
<n>- Extract important variables from the dataset<br>
<n>- Detect outliers and anomalies (if any)<br>
<n>- Test underlying assumptions<br>
<n>- Determine the optimal factor settings<br>
2. Steps<br>
(1) Import libraries and dataset<br>
(2) Check for missing values<br>
`df.isnull().sum()` which is showing how many null values we have in our dataset<br>
`df.info()` which is showing the the datatype, the number of null-values and the number of rows.<br>
`for col in df.columns:`<br>
&emsp;`print('{} : {}'.format(col,df[col].unique()))` which is checking for wrong entries like symbols -,?,#,*,etc.<br>
- If there are null values in our dataset in form of '?' only but pandas are not reading them so we will need to replace them into _np.nan_ form: <br>
`for col in df.columns:`<br>
&emsp;`df[co].replace({'?':np.nan},inplace=True)`<br>
3.[data cleaning](https://www.process.st/templates/data-cleaning-checklist/)<br>
4. Visualising missing values<br>
With the help of **_Heatmap_**, we can see the amount of data that is missing form the attribute. Then we can make decisions whether to drop these missing values or replace them. Usually dropping the missing values is not advisable but sometimes it may be helpful too.<br>
`sns.heatmap(df.isnull(),cbar=False,cmap='viridis')`<br>
if there are many missing values, we cannot drop them as it may be important for our prediction<br>
5. Replacing the missing values<br>
e.g. replacing with mean<br>
`num_col = ['column1','column2']`<br>
`for col in num_col:`<br>
&emsp;`df[col]=pd.to_numeric(df[col])`<br>
&emsp;`df[col].fillna(df[col].mean(),inplace=True)`<br>
6. Asking analytical questions<br>
This is the most important part in EDA. Try to ask questions related to **_independent_** variables and **_target_** variables. For example - how fuel_type will affect the price of the car?<br>
we can first check the correlation between different variables, this will give us a roadmap on how to proceed further.<br>
`plt.figure(figsize=(10,10))`<br>
`sns.heatmap(df.corr(),cbar=True,annot=True,cmap='Blues')`<br>
then we can check the correlation coefficient from the heatmap and summarise all the positive correlations (c>=0.5) and negative correlations (c<0)<br>
7. Visualisation<br>
8. Conclusion from the plots



