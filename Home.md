# Short Name

Watson Document Classifier

# Short Description

Leverage Twilio, Watson Discovery and MLB Fantasy Data to create a TJ Bot that is capable of having a conversation and about your favorite baseball teams.

# Offering Type

Cognitive

# Introduction

A TJ Bot is a robot that can be used to access Watson services in a fun way. In this journey we use a TJ Bot in conjunction with Watson Services, Twilio, and MLB data to create a "Sports Buddy". 

# Author

By Rich Hagarty

# Code

* https://github.com/IBM/tjbot-sports-buddy/

# Demo

N/A

# Video

* https://www.youtube.com/watch?v=NJ87_rYfH0c

# Overview

In this developer journey we will build a TJBot that knows baseball. Using Watson Discovery, TJBot will give you insight about your favorite teams, such as their current league standing, their upcoming schedule, and links to a few relevant articles from Watson News. Additionally, we will add Twilio to show a developer how to send SMS text messages to a user.

When the reader has completed this journey, they will understand how to:

 * Build a TJBot that converses using Watson Conversation
 * Use Watson Text to Speech and Speech to Text services to converse with TJBot
 * Use Watson Tone Analyzer to determine your sentiment about your favorite teams
 * Use Watson Discovery News to find news articles about your favorite teams
 * Query 3rd party data sources to get the latest Major League Baseball (MLB) data
 * Use Twilio to send SMS text messages with team schedules and news article links

# Flow

![](https://github.com/IBM/tjbot-sports-buddy/blob/master/doc/source/images/architecture.png)

1. The user speaks to the TJ Bot via the USB microphone.
2. The TJ Bot invokes the Watson Speech to Text service to translate what the user said.
3. The TJ Bot invokes the Watson Conversation service to create a dialog between the user and the TJ Bot, here is where we ask the user about their favorite baseball team.
4. The Watson Conversation service invokes the Watson Discovery service to find news about the user's favorite team.
5. The Watson Conversation service invokes the Watson Tone Analyzer service to see how the user feels about the team's prospects for the season.
6. The Watson Conversation service calls out to the MLB data site (FantasyData.com) to find the team's future schedule.
7. Optionally, if the user agrees, the Watson Conversation service calls out to Twilio to send the user the schedule and news about their favorite team, asking for their phone number in the process.
8. All responses going back to the user use the Watson Text to Speech service.
9. The TJ Bot's speaker plays the audio back to the user.

# Included components

* [Watson Conversation](https://www.ibm.com/watson/developercloud/conversation.html): Build, test and deploy a bot or virtual agent across mobile devices, messaging platforms, or even on a physical robot.
* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.
* [Watson Text to Speech](https://www.ibm.com/watson/developercloud/text-to-speech.html): Converts written text into natural sounding audio in a variety of languages and voices.
* [Watson Speech to Text](https://www.ibm.com/watson/developercloud/speech-to-text.html): A service that converts human voice into written text.
* [Watson Tone Analyzer](https://www.ibm.com/watson/developercloud/tone-analyzer.html): Uses linguistic analysis to detect communication tones in written text.

# Featured technologies

* [Twilio](https://www.twilio.com/): Integrate voice, messaging, and VoIP into your web and mobile apps. 
* [MLB Fantasy Data](https://fantasydata.com/): A leading provider of real time sports data and content across multiple sports, serving fantasy, media and mobile clients worldwide.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog

* https://developer.ibm.com/code/wp-admin/post.php?post=15211&action=edit

# Links

* [Build a Chatbot that Cares: Part 1](https://medium.com/ibm-watson-developer-cloud/build-a-chatbot-that-cares-part-1-d1c273e17a63): Part 1 of this tutorial walks you through the software of a chatbot.
* [Build a Chatbot that Cares: Part 2](https://medium.com/ibm-watson-developer-cloud/build-a-chatbot-that-cares-part-2-66367cf26e4b): Part 2 of this tutorial walks you through hardware assembly and Raspberry Pi setup.
