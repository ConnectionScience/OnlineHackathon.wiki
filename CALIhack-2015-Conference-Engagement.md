CALIhack Outline for Session Planning:

NOTICE: This doc is public and the content provided in this doc is contributed and shared under Creative Commons Attribution License.

* Content migrated from: https://docs.google.com/document/d/1IcCrBLcJQI75Xn_bUA6ysdN9Z3X2az_JXxyqvexXP7c/edit#
* Snapshot in html as of 7pm June 19, 2016 at: http://firsttodisclose.github.io/OnlineHackathon/CALIhack.html 

# Topic: 
 
Discuss/Brainstorm CALI Legal Hackathon as Mini-Session Inside Future CALI Planning Session, Saturday June 20, 12pm Mountain / 2pm Eastern

# Description:

Using Mass-Scale Collaboration approach to engage all participants directly in brainstorming session on potential future CALI Hackathon.  Process is to have attendees operate in multiple rounds using easy/quick bursts of activity.  The rounds start with broader ideation and narrow down with each sequential round.  The topic for each round is ideally based on a context-appropriate framing in view of the prior rounds input or feedback. Twitter is a good fit for this.  The process has also been shown to work using webforms that provide real-time reporting via an online database or spreadsheet.  
Concept of Rounds:

The first round could be a basis framework like:

What topics should a CALI Legal Hackathon focus on? (eg Access to Justice, Legal Education, Contracts and Transactions, etc)

After a short period (maybe 5 minute? or 2 minutes could be faster and better) for people to propose ideas, the round would end.  Then the RATINGS of the ideas proposed would begin.  

The MIT mass-scale process uses input and feedback as the two functional parts of each round.  For this CALIhack implementation, the ratings would provide feedback needed to conclude each round.  The first round starts with “input” (ie “what topic”?) and concludes with “rating” the ideas proposed.  

The second round could be to discuss what aspect of the top topic should be explored.  For example, if Access to Justice was the clear top topic then the next round could focus on what projects or problems the Hackathon should address.  Or if the top topic related to hackathon on better ways to use MOOCS in classrooms then the next round could ask which existing or emerging MOOC platforms people want to focus on, or to ask what types of projects to hack on a MOOC would people propose (eg use a MOOC to educate flipped classroom across several law schools and build-in a mini-class project enabling students to work on teams and engage with students on other teams in their own law school or other law schools to discuss how they approached the projects and/or to provide feedback on the projects of other teams and to receives feedback from teams and/or feedback from volunteer lawyers or other professors, etc.).  

If there were a few top rated topics proposed and no clear single top topic, then the second round could explore various aspects of the top topics.  For example, the second round could go directly to ratings based on a curation of the top topics arising from the first round and could ask for rating on a few scales for each proposed topic, such as 1-5 star rating on each of the following criteria: a) Relationship of this Topic to Academic Priorities, b) Fun-Factor/Popularity of this Topic, c). Relationship of this Topic to CALI Priorities, etc.  In this way, the result of Round 2 would be a quick read-out of the aspects of each top topic from round one that are deemed important, urgent, cool, strategic, innovative, etc.  Like this:

Round 2: Rate Proposed Hackathon Topics:

#Access2Justice
Focusing Hackathon on Access to Justice Related Topics
a) 1-5 Stars: Relationship of this Topic to Academic Priorities, 
b) 1-5 Stars: Fun-Factor/Popularity of this Topic, 
c) 1-5 Stars: Relationship of this Topic to CALI Priorities

#Slack
Using Slack for Legal Education Classrooms and Administration
a) 1-5 Stars: Relationship of this Topic to Academic Priorities, 
b) 1-5 Stars: Fun-Factor/Popularity of this Topic, 
c) 1-5 Stars: Relationship of this Topic to CALI Priorities

#MOOCS
Developing MOOCS for Legal Education
a) 1-5 Stars: Relationship of this Topic to Academic Priorities, 
b) 1-5 Stars: Fun-Factor/Popularity of this Topic, 
c) 1-5 Stars: Relationship of this Topic to CALI Priorities

## Why Twitter For Rounds? 

If we use Twitter (as is recommended to pull this off in no time and with no budget but using only existing stuff we have laying around already) then the way we do that is by presenting each idea proposed on a webpage and making them clickable with a unique hashtag.  Literally what we do, is a “five-star rating hack” developed for the ABA-MIT Appathon (but not implemented) whereby each idea is presented with a set of 5 icons representing 1-5 star rating.  Each icon has embedded inside it a link.  The link auto-generates a Tweet.  The auto-generated Tweet has embedded within it the hashtags for the event and engagement (#CALICon15 and #CALIhack respectively) and for the object being rated (eg the proposed topic or other idea, such as #MOOC or #Access2Justice, etc) and for the rating on the object (eg #2stars or 4stars, etc).  The full syntax of the link looks like this:

[coming soon]

The second round, in view of results of first round, could focus on projects and process, like:

How should projects be presented and feedback provided for the Hackathon?

Attendees (and possibly broader community who are on road back home or joining from home) offer ideas on topics, projects, formats, etc for potential future CALI Hackathon.  

The topics will be geared toward proposing ideas, discussion and reflecting prioritization or other feedback on potential future CALI Legal Hackathon.  

## Technical Process/Configurations/Links

Generally, this will involve setting up a facilitation page (can host at MIT.edu/Law for the moment) where people with smart phones, tablets, laptops, etc can see the then-current round and easily explore the options for any given round to contribute relevant ideas or rate ideas.  It would also make sense to reserve a namespace in the CALIcon15 Slack organization for a series of Slack Channels dedicated to each round.  

This represents most current integration by Jason Walsh for CALIhack (from yesterday):

I'll look at pushing the #CaliHack hashtags to a Google spreadsheet a bit later today. I should be able to get updates in 
   https://docs.google.com/spreadsheets/d/1AaYCEQPveDGg6gnKeDyQiR8UIdD7oCWsFOfx1tLGuFI/edit#gid=0

I'll need to add in timing support but for the initial view I'm just going to poll with 

  https://gist.github.com/jwalsh/0c65861d43549cae2f06

Here is a screenshot of the Google Spreadsheet:


## General Context, Background & Potential Configurations:

Implementation using Twitter Hashtags (this implementation assumes use of “TweetPing” but we can do it with a normal web browser): https://github.com/ConnectionScience/TweetPing/wiki/Broad-statement-of-requirements-of-functionalities-for-Tweetping--voting-tool-as-stated-by-MIT-(Dazza-Greenwood) and https://github.com/ConnectionScience/TweetPing/wiki/Old-Wikipage-for-MOOC-on-Prior-Human-Dynamics-Site   Using a regular web browser, this services (found by Lloyd) could potentially be integrated for this purpose: http://twitterfall.com/?trend=%23CALIhack%21%231F3547  

Conceptual basis for multi-round mass-scale collaboration and decision making: https://github.com/CIVICS/Resources/tree/master/Projects/MassScaleCollaboration 

Example using Brooklyn Law School students to develop a legal article for law.MIT.edu news/updates blog section in 5 minutes as a group of around 25 students: (YouTube review of the class session link here) (also add Google JavaScript to show how we used a form-driven process instead of Twitter for this implementation) 

Integrating, configuring, sequencing use of Twitter, Slack, an online database or Google Spreadsheets, etc will require some thought.  I plan to chat with Jason tonight about how best to do this for tomorrow.  Here are some thoughts on use of Slack:

One potential good use of Slack for tomorrow could be some sub-channels related to ideas or themes arising from one or more rounds that people really want to explore more deeply.  Based on prior use of this type of approach with groups, it is predictable that people will want to talk about particular projects, and some may want to talk about particular technologies that are much narrower than general or broader discussion of the happenings of an entire round.  Some people may also (probably) want a way to discuss next steps after the CALI 2015 conference, and there is always a contingent of people interested in how we arranged the MIT mass-scale collaboration approach and to talk about alternative methods and approaches (eg DIGG, Google Moderator, and a slew of other potential alternatives).  

Another good use of the Slack org could be to create a channel or channels for each round.  So, one channel could be CALIhackTweetsRound1. In Twitter Channel friendly syntax one would have a shorter channel name all in lowercase, such as #discussround1 followed by #discussround2 and so on.  It is also possible to integrate Twitter feeds to Slack.  I think I remember this can be focused on a hashtag.  If so, then each round could also have an accompanying twitter channel such as #tweetround1 and #tweetround 2 to make it easy for everybody to review each tweet created for each round inside of Slack.  The channel where all tweets are dumped for each round *could* be the same as where the ideas are discussed for each round but it would likely be a cleaner interface and simpler user experience if there were a separate channel for each discussion apart from the channel for Tweets.  The flow is Slack discussion can be broken badly by the sudden introduction of a bunch of tweets that have nothing to do with the question or thread one is in the middle of replying to and trying to engage on.  So, the tweet channels should probably not be the same channel where people discuss the ideas.  One approach could be:


Slack Channels For Round 1:
#discussround1
#tweetround1

Slack Channels For Round 2:
#discussround2
#tweetround2

Slack Channels For Round 3:
#discussround3
#tweetround3

It is not easy to use slack as a direct method of the ratings or to hack directly inside the Slack code-base to configure and sequence a multi-round large group engagement that auto-feeds subsequent rounds with results from prior rounds or that provides ratings services in a fine-tuned manner or the other aspects of the MIT approach.  But Slack is a great place to chat so it should be used to chat about topics related to CALIhack and the discussion that may take place on Saturday. 

Next Steps:

* Check with John M on whether/how this is a good fit for his session tomorrow.

* (1) to formulate the overview, guidelines, purpose, etc of a CALIcon2016 Hack, and (2) to figure out the simplest way in which to excite and engage thought, dialog and voting in tomorrow's session, which is our best shot at capturing an already available audience. I believe that keeping the process clean and simple will for tomorrow will be the way to fit well with how John Mayer and the CALI attendees operate best in a session like the one planned for tomorrow.

* Have in-room assist by Lloyd, Harold (Sally? Others?) to help move things forward (so people know the time to propose ideas or rate ideas is starting or ending, etc), and answer questions, etc. 
