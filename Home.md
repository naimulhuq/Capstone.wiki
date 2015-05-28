# Airline Twitter Sentiment Analysis

## Introduction

Anyone who travels regularly recognizes that airlines struggle to deliver a consistent, positive customer experience. Through extensive interview and survey work, the American Customer Satisfaction Index (http://theacsi.org/) quantifies this impression. As a group, airlines fall close to the bottom of their industry rankings, just above the Postal Service, Health Insurance, Television and Internet Service companies.  

Air travellers have stated issues related to their travel experience through tweets which needs to be analyzed so that air line operators can identify, understand and fix those issues to improve their overall service quality. 

The purpose of this report is to perform a “Sentiment Analysis” job about problems of each major U.S. airlines regarding their services. We will classify tweets based on emotion (e.g. anger, joy etc.) and polarity. In contrast to the classification of emotions, the classification of polarity function will allow us to classify some text as positive or negative. We will separate the text by emotions and visualize the words with a comparison cloud after removing stop words and applying stemming. This word cloud model will assist airline operators to understand traveller’s emotion / experience regarding their services.    

## Dataset

We will be using the “Airline Twitter Sentiment” dataset from “CrowdFlower” website. Twitter data was captured from February, 2015. 

http://www.crowdflower.com/data-for-everyone Added: February 12, 2015 by CrowdFlower

From this airline dataset we will use the following attributes for our analysis.

Attributes        | Data Characteristics
----------------- | ---------------------  
_unit_id	  | Int
_id	          | Int
_country	  | Factor
_city	          | Factor
airline_sentiment | Factor
airline	          | Factor
text	          | Factor
tweet_coord	  | Factor
tweet_id	  | Num
tweet_location	  | Factor
user_timezone	  | Factor

However, the dataset has other 16 attributes which we will not considered for this analysis. These attributes are: created_at, golden, missed, started_at, tained, channel, trust, worker_id, region, ip, negativereason, airline_sentiment_gold, name, negativereason_gold, retweet_count, tweet_created.  

## Approach

An overview of the steps that I have considered for this sentiment analysis is stated below. 
  
![Process](https://github.com/naimulhuq/Capstone/blob/master/MOT1.550.eenie_.jpg)