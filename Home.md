#LATEST UPDATES:  
##COLORFUL BUBBLES OF PORTFOLIO VARIANCE DISTRIBUTION.....(2016/08/29 15:20)
![](https://cloud.githubusercontent.com/assets/21287572/18064240/87345a56-6dfc-11e6-8c20-77c05d4ba066.png)



#Software Snapshot  
This page displays the current status of this software design (by image)
## Testing Database:  
US cap top 50 stocks'26 years daily data from Yahoo Finance
![](https://cloud.githubusercontent.com/assets/21287572/18038162/38a0eaa2-6d62-11e6-9cd1-537b897617aa.png)  
## Stock Analysis/visualization interface:  
@technical indicators current only include MACD, MA, EMA, OBV, BBAND, RSI, Candle Chart.  
@Indicators to display/ time span/ stock ticker are configurable.    
@Latest market information need internet access.  
@being able track the position of the cursor and display the value.   
** Candle Chart need to be rewrite...it is not beautiful and is misleading when time span is large!  
** Stock split still need to be adjudged.   
![](<a href="http://tinypic.com?ref=rsfw5l" target="_blank"><img src="http://i67.tinypic.com/rsfw5l.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)  
[IMG]http://i67.tinypic.com/rsfw5l.jpg[/IMG]  

![](https://cloud.githubusercontent.com/assets/21287572/18038161/367b5b2c-6d62-11e6-90cf-5c8716f09d61.png)
![](https://cloud.githubusercontent.com/assets/21287572/18038462/7c85fcd6-6d66-11e6-9e1a-f04e4d931989.png)
![](https://cloud.githubusercontent.com/assets/21287572/18039073/3e118a40-6d6d-11e6-8b10-ea3c0add231d.png)
## Portfolio interface  
![](https://cloud.githubusercontent.com/assets/21287572/18038163/39be7846-6d62-11e6-8273-8630cc750aa3.png)  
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



