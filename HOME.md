## 1. Introduction
Fake news has been present in the society for a long time, but recent advances in social media platforms and technology, in general, have allowed these news articles to propagate very fast. Fake news, defined by the New York Times as “a made-up story with an intention to deceive, often for a secondary gain,” is arguably one of the most serious challenges facing the news industry today. In a December Pew Research poll, 64% of US adults said that “made-up news” has caused a “great deal of confusion” about the facts of current events. It is challenging and even unrealistic to identify rumors and hoaxes in the information age relying only on the traditional human-based fact checkers, due to both the tremendous scale and the real-time nature. We can leverage on
machine learning / deep learning techniques for the problem of stance detection.

In this project, we are planning to develop a stance detection tool that can automatically reason about the relationship between a new headline and body text. In other words, the task is to identify whether a headline-article body pair agrees, disagree, discuss, or unrelated. This tool can be used as a building block to develop an automated veracity checker which can quickly check the veracity of a new claim based on the agreement with the claims made by other news organization with the known level of reliability and bias.

## 2. Related Work

Since this fake news dataset is new, there are not enough papers to address this dataset. However, the stance detection and text classification task are thoroughly studied.

There is one paper which is closely related to our problem where they are doing stance detection on Twitter tweets. In this task, given the tweet and the target i.e a politician, the goal is to estimate whether the tweet is in favor, against, or neutral toward the given target. The previous task is quite similar to our job given the article body we have to predict whether it is agreeing, disagreeing, discussing or unrelated to a given headline. 

