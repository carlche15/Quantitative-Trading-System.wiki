### #LATEST UPDATES:  
### ## ## "Cross-Correlation & SVM, R Neural Network approach" tested, resulted a slight improvement in prediction.(2016/11/10)   
### ## ##  From Now on, the active construction of Portfolio Go! will temporarily stop since the trading system infrastructure is almost complete and stable. New stage's work will be focus on testing latest, unexplored, models or ideas as well as developing my model(2016/11/11)   
### ## ## Risk Management module updates: parameters sensitivity, industry/market exposure, massive drawdown control added!(2016/11/11)  
### ## ## 15 "alpha" stage trading models tested on this application...(2016/10/26)  
### ## ## PORTFOLIO STRATEGY EXECUTION ANIMATION FEATURE ADDED.....(2016/09/13)  
### ## ## COLORFUL BUBBLES OF PORTFOLIO VARIANCE DISTRIBUTION.....(2016/08/29 15:20)
![](https://cloud.githubusercontent.com/assets/21287572/18064240/87345a56-6dfc-11e6-8c20-77c05d4ba066.png)



#Software Snapshot  
This page shows the developed features of this application  
## Database Module:  
Programmed special functions to constructed, update database; to retrieval data, transform data type and extract information for further usage. The current testing database contains US cap top 50 stocks'26 years daily data from Yahoo Finance. (UPdates: Prime Database:Rusell)
![](https://cloud.githubusercontent.com/assets/21287572/18038162/38a0eaa2-6d62-11e6-9cd1-537b897617aa.png)  
## Stock Analysis/visualization interface:  
@technical indicators current only include MACD, MA, EMA, OBV, BBAND, RSI, K/D/J lines, and Candle Chart.  
@Indicators to display/ time span/ stock ticker are configurable.    
@Latest market information need internet access.  
@being able track the position of the cursor and display the value.   
** Stock split still need to be adjusted.   
![](https://cloud.githubusercontent.com/assets/21287572/18612349/8a050e96-7d25-11e6-9158-1baa618a13f7.png)``
![](https://cloud.githubusercontent.com/assets/21287572/18612356/bccc1950-7d25-11e6-82a1-d2278fa859ba.png)
![](https://cloud.githubusercontent.com/assets/21287572/18612360/c9afdfbc-7d25-11e6-8971-5fa11fb9de41.png)
![](https://cloud.githubusercontent.com/assets/21287572/18612359/c5f245f4-7d25-11e6-867b-a60fb08ea160.png)

## Portfolio Module:  
This module currently consists of four parts:   
Provide both Passive and Active portfolio management strategy testing tools. 
For passive management strategies, the positions of different stocks are unchanged through the entire investing period. The application will display the capital graph and position information of this strategy. As for active management strategy, the positions change on the daily base according to pervious and current information on the portfolio under the guidance of alpha model.  To convenient the model construction, some simple operators are provided to users such as +-close (delay), +-avg_returns(delay,period), +-std(delay,period), RSI(delay,period) and so on. A strategy (alpha model) could be a single operator or an expression formed by an algebraic combination of operators or a slice of python script. To make a fancier appearance, I added an animation module to visualize the position and capital changes during the whole period.  


![](https://cloud.githubusercontent.com/assets/21287572/18612362/d759f2d8-7d25-11e6-901d-b7661b5c3566.png)
![](https://cloud.githubusercontent.com/assets/21287572/18612365/d75cfb72-7d25-11e6-8315-bb478f813382.png)
![](https://cloud.githubusercontent.com/assets/21287572/18612363/d75cea1a-7d25-11e6-8c3a-75963173e9dc.png)
`ticker2=["AAPL","GOOG","MSFT","XOM","BRK-A","AMZN","FB","JNJ","GE","T",
         "WFC","JPM","WMT","VZ","PG","PFE","CVX","KO","V","HD","ORCL",
         "CMCSA","INTC","MRK","DIS","PEP","IBM","PM","CSCO","BAC","UNH",
         "MO","C","BMY","AMGN","MDT","GILD","SLB","MCD","MMM","ABBV","KHC",
         "CVS","MA","AGN","UPS","NKE","QCOM","HON","WBA"]
weights2=list(np.random.randn(len(ticker2)))
p1=Portfolio(connection,ticker2,start,end,weights=weights2)`  
![](https://cloud.githubusercontent.com/assets/21287572/18039251/fa7c0880-6d6e-11e6-9042-a3564b481367.png)
## Portfolio Risk distribution  
@share weighted or unweighted configurable.  
** The size of the bubble still needs to be determined: in the second img below, this software fails to display the logical result!  
***

![](https://cloud.githubusercontent.com/assets/21287572/18038167/409d5308-6d62-11e6-815f-751f3b59f4f2.png)
![](https://cloud.githubusercontent.com/assets/21287572/18039250/f70d817e-6d6e-11e6-8ba9-46872ca5e714.png)
![](https://cloud.githubusercontent.com/assets/21287572/18064240/87345a56-6dfc-11e6-8c20-77c05d4ba066.png)



