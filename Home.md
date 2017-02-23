#Detecting Hot News from Twitter Feeds
Given a list of twitter feeds of several news agencies, the task is to detect the breaking news.

##STEP 1: Downloading the latest tweets
Every 10 minutes a query is sent to the storage to find the last time that the information
of each news agency has been updated. Based on these information the latest news are downloaded.

##STEP 2: Storing tweets into storage
The latest downloaded news are added to the data storage i.e. I only add the new tweets
which are not already in the database.

##STEP 3: Read recent tweets from the dataset
A query is sent to the database to retrieve the latest news which are not in the clusters.

##STEP 4: Clustering tweets

###STEP 4.1: Normalizing tweets
URLs, emoji's etc are removed from each tweet. The tweets are tokenized and stemming and stop-word 
removal is performed on each tweet.

###STEP 4.2: Create/Update clusters
This step is an iterative process. In each iteration a new tweet comes in and based on the similarity of the tweet to the existing clusters, the current tweet is assigned to a cluster. If the current tweet is not similar to the existing clusters, the current tweet forms a a new cluster.

####Similarity Measure:

The similarity measure is defined as:

<a href="https://www.codecogs.com/eqnedit.php?latex=similarity&space;=&space;cosine(tfidf_{tweet},&space;tfidf_{cluster})&space;*&space;\exp(\frac{-(T_{tweet}&space;-&space;T_{cluster})^2}{2\sigma^2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?similarity&space;=&space;cosine(tfidf_{tweet},&space;tfidf_{cluster})&space;*&space;\exp(\frac{-(T_{tweet}&space;-&space;T_{cluster})^2}{2\sigma^2})" title="similarity = cosine(tfidf_{tweet}, tfidf_{cluster}) * \exp(\frac{-(T_{tweet} - T_{cluster})^2}{2\sigma^2})" /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=T_{tweet}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?T_{tweet}" title="T_{tweet}" /></a> is the time the tweet is created at and <a href="https://www.codecogs.com/eqnedit.php?latex=T_{cluster}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?T_{cluster}" title="T_{cluster}" /></a> is the time center of the cluster. 
So, if a tweet and a cluster are distant in time domain, the tweet has less chance to belong to that cluster.

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" /></a> is a parameter of the similarity measure, and captures the width of the bell-shaped function. 

###STEP 4.3: Remove inactive tweets
The clusters that are old (i.e. their time centre is more than 24 hours old) are removed
from the list of clusters.

##STEP 5: determining important news
The importance of each cluster is defined as:

<a href="https://www.codecogs.com/eqnedit.php?latex=importance&space;=&space;(\sum_{t&space;\in&space;C}&space;n_{likes}(t)&plus;&space;n_{retweets}(t))," target="_blank"><img src="https://latex.codecogs.com/gif.latex?importance&space;=&space;(\sum_{t&space;\in&space;C}&space;n_{likes}(t)&plus;&space;n_{retweets}(t))," title="importance = (\sum_{t \in C} n_{likes}(t)+ n_{retweets}(t))," /></a>

where t is a tweet in cluster C, and <a href="https://www.codecogs.com/eqnedit.php?latex=n_{likes}(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n_{likes}(t)" title="n_{likes}(t)" /></a> is the number of times 
tweet t has been liked and <a href="https://www.codecogs.com/eqnedit.php?latex=n_{retweets}(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?n_{retweets}(t)" title="n_{retweets}(t)" /></a> is the number of times the tweet 
t has been retweeted. 

##Future Work:
###As the clustering is performed in an online manner and we are using a fixed threshold to determine the
similarity of two clusters, fragmentation might happen. This would lead to several duplicate clusters that
 belong to the same topic. A second pass should be added to combine duplicate clusters.

### Treating Named Entities differently can improve the accuracy of the system. Using an already trained named entity recognizer (e.g. by using Stanford NLP) we can find the Peoples, locations etc. from the tweets and improve the accuracy of clustering.

###Using a Topic Modeller (E.g. LDA), we can group the news about the same topic. Then we can perform Event clustering on each topic separately.  This way we can recommend the hot news news to the subjects based on the 
topics they like.