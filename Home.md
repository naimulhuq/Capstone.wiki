# Airline Twitter Sentiment Analysis

## Introduction

Anyone who travels regularly recognizes that airlines struggle to deliver a consistent, positive customer experience. Through extensive interview and survey work, the American Customer Satisfaction Index (http://theacsi.org/) quantifies this impression. As a group, airlines fall close to the bottom of their industry rankings, just above the Postal Service, Health Insurance, Television and Internet Service companies.  

![ACSI Survey Ranking ](https://github.com/naimulhuq/Capstone/blob/master/Graph/ACSI%20Industry%20Score.PNG)

### Brief context about the problem

A number of airlines from different operators are operating in different routes and assisting people to travel their preferred destination. Due to a great demand of air travel and strong competition between airlines, travellers are getting an increased choice of airline, airport, price and service. However, the standard of services varies. On the contrary, it is important for airline operators to remain competitive in terms of price and being preferred by travellers based on the service quality. Therefore, it is important for airline operators to understand traveller’s emotions and identify factors related to their services which might affect their brand preference. 

### Statement of the Problem

US airlines struggle to deliver a consistent, positive customer experience. Air travellers have stated issues related to their travel experiences in social media which needs to be analyzed so that air line operators can identify, understand and fix issues to improve the overall travel experience. 

### Proposal

The purpose of this report is to perform a “Sentiment Analysis” job about problems of each major U.S. airlines regarding their services. I will classify tweets based on polarity. The classification of polarity function will allow us to classify some text as positive or negative. I will tokenize the texts and separate key words based on polarity. I will prepare a model with tokenized terms which will assist airline operators to understand traveller’s sentiment regarding their services. Finally, I will run Naïve Bayes to check the accuracy of the model.      

• Perform sentiment analysis
• Perform exploratory data analysis 
• Tokenize texts and build a model with unigrams  
• Check the prediction of the model with reality through Naïve Bayes   

## Dataset

I have used “Airline Twitter Sentiment” dataset from “CrowdFlower” website. 

A sentiment analysis job about the problems of each major U.S. airlines was performed based on this dataset. Twitter data was captured from Feb., 2015 and contributors were asked to first classify positive, negative, & neutral tweets, followed by categorizing negative reasons (such as "late flight").

From this airline dataset I have primarily used the following 6 attributes for the analysis.

Attributes        | Data Characteristics
----------------- | ---------------------  
_unit_id	  | Int
_id	          | Int
_country	  | Factor
_city	          | Factor
airline	          | Factor
text	          | Factor

However, the dataset has other 16 attributes which I have not considered for this analysis. These attributes are: created_at, golden, missed, started_at, tained, channel, trust, worker_id, region, ip, negativereason, airline_sentiment_gold, name, negativereason_gold, retweet_count, tweet_created, user_timezone, tweet_coord, airline_sentiment, tweet_id, tweet_location.    

Source: http://www.crowdflower.com/data-for-everyone (added: February 12, 2015 by CrowdFlower)

## Approach

An overview of the steps that I have considered for this sentiment analysis is stated below. 

