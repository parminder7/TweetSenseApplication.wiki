##Step 1: Gathering Tweets

The Twitter datasets is available to the developers through their API. There are two different flavours of Twitter API: REST and Stream. The RESTful API provides the functionalities like authoring a new tweets, fetching the list of followers, and more. On the other hand, Streaming API gives access to the Twitter’s global stream of tweet data. There exists lots of open source third party C# packages for accessing Twitter Streaming API such as Tweetinvi, LinqToTwitter, TweetSharp, and Twitterizer. In order to work with Twitter Streaming APIs, we also need to get four keys (API Key, API Secret Key, Access Token, and Access Token Secret) by registering application on Twitter developer website.

**Decision.** For the project, we used the Tweetinvi, .NET C# library to access the Streaming API. 

**Rationale.** Out of all above mentioned packages, Tweetinvi is famous and easy-to-use. My experience working with this API is quite good. Although Tweetinvi is not well documented, but the CodePlex discussion forum is quite useful for understanding the API well.

![Snapshot from file showing the format of gatheredtweets](https://github.com/parminder7/TweetSenseApplication/blob/master/img/tweet.png) 

_Figure 2. Snapshot from file showing the format of gathered tweets_

For the project, we are assembling tweets by given keyword for which geolocation is set (i.e. tweets which are published with location) and are written in English language. For example, in Figure 2, the tweets are collected with keyword set to “Obama”. Each line in file refers to a unique tweet where ID represents the tweet id, Text represents the tweet text, Time represents the publish time of tweet, and Latitude and Longitude are the coordinates of the location from where tweet is shared.

