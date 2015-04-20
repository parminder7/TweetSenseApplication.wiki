To access and interact with HDInsight cluster, we used Microsoft .Net SDK for Hadoop which is open source, and allow us to manage and submit Map Reduce job on cluster programmatically. Moreover, HDInsight .Net SDK can be installed as Nuget package.

There are two fundamental pieces of Map Reduce job: Map step and Reduce step. In Map step, master node takes input, divides it into parts, and assign these to worker nodes, whereas worker processes subpart of the job and hands the intermediate results to the master node. On the other hand, in Reduce step, the master node pulls the intermediate results for the reducer input and sorts them. Reducer takes the input and combines them in a pre-defined way to yield the final output. 

## (i)	Map Reduce Job : Map Function 

For the project, we wrote a map function that takes raw input stored in the Azure blob storage and perform sentiment analysis on each tweet. The map function reads content from the input files (created at step 1 and shown in Figure 2) line by line and emits <Country, Polarity> as intermediate key-value pair corresponding to each tweet (as shown in Figure 5). To obtain this output, our map function perform two operations on each tweet: 

### 1. Perform reverse Geocoding. 
It is to convert the geo-coordinates (latitude, longitude) to geo-location corresponding to each tweet. For this, we used Google Geocoding API. This API takes input in the query string format and returns output in the form of JSON or XML which contains too much details related to geo-coordinates such as address, county, province, country name, and city. For the project scope, we only focused on country name and emitted country name as intermediate key.

**Rationale.** The reason of choosing Google Geocoding API is that it is free. Moreover, a post [6] compares the Google Geocoding API with other available APIs such as Bing Maps Geocode, Cloudmade Geocoding, MapQuest Geocoding, OpenAddresses and Yahoo PlaceFinder. Through performance test, authors says that Google Geocoding API is the fastest and has 100% uptime.  

![Map function](https://github.com/parminder7/TweetSenseApplication/blob/master/img/mapper.JPG) 

_Figure 5. Showing input/output details of Map function_

### 2. Perform Sentiment Analysis. 
This operation classifies the tweet text as either positive, negative or neutral. For this, we used Stanford CoreNLP for .NET which provides a set of natural language analysis tools like the par-of-speech tagger, named-entity recognizer, sentiment analysis and more. 

**Rationale.** According to [9] paper, Stanford CoreNLP sentiment prediction system follows a new deep learning model that builds up a representation of whole sentence based on the structure of sentence. This model computes the sentiment based on the how words compose the overall meaning of longer phrases rather than looking at words in isolation and summing up to predict the sentiment which is followed by most sentiment prediction systems. Through experiment, the authors show that their model can obtain 80.7% accuracy on fine-grained sentiment prediction than other commonly used models such as Naïve Bayes, SVM and Naïve Bayes with bag of bigram features by evaluating on test sets. In addition to this, the authors claims that their model is the only model which can capture the effect of contrastive conjunctions accurately.


## (ii)	Map Reduce Job : Reduce Function

![Reduce function](https://github.com/parminder7/TweetSenseApplication/blob/master/img/reducer.JPG) 

_Figure 6. Showing input/output details of Reduce function_

For the project, we wrote the reduce function that takes the intermediate results <Country, Polarity> as input and emits output in the form of <Country, %Positive %Neutral %Negative>. The final output represents the percentage of total positive tweets, the percentage of total neutral tweets and the percentage of negative tweet corresponding to particular country on certain topic of interest. As shown in Figure 6, the output with ‘Turkey’ as key represents that 33% of total tweets have neutral opinion about “Obama” whereas 66% of tweets have negative polarity for “Obama” (Oops!).  
