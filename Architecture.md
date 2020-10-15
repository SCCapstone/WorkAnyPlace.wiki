# 1. SPA or Traditional?

# 2. URLs

# 3. REST API

# 4. Views
## Toolbar
![](https://i.imgur.com/PG4RlFR.png)

At the bottom of every page that will allow the user to jump to one of four main pages.

## Messages Overview
![](https://i.imgur.com/m357GZd.png)

A list of all the conversations.

## Messages Header
![](https://i.imgur.com/FR1mpQX.png)

The header at the top of the Messages page, has a button to start new conversations.

## Conversation Content
![](https://i.imgur.com/qwx4Lww.png)

The messages between a job poster and a job worker.  Each message has a timestamp and is next to the profile picture of the user who said it.

## Conversation Header
![](https://i.imgur.com/CiiU9XY.png)

The header at the top of a conversation, says the name of who the conversation is with and has a back button that takes the user back to the Messages page.

## Message Box
![](https://i.imgur.com/ZIWDr7q.png)

The place where users type information/messages.  Used both on the the Conversation page and all of the app when inputting information.

## Search Bar
![](https://i.imgur.com/02ljrzr.png)

This is not necessarily what our search bar will look like but there will be multiple search bars across the app to search through posted jobs, accepted jobs, or conversations.

## Job Content List
![](https://i.imgur.com/FWMwss7.png)

## Job Posting Content List
![](https://i.imgur.com/nCtgfM3.png)

A list of all the posted jobs, the same view would be on the Jobs page and My Jobs page.

## Scroll Bar
![](https://i.imgur.com/rmtQCO5.png)

The scroll bar is on the right side of any page that has a list too big to fill in the screen.  

# 5. Database Schema
## Users
-name: string  
-dob: number  
-username: string  
-password: string  
-email: string  
-jobsCompleted: number  
-hoursWorked: number  
-createdJobs: number  
-moneyMade: number  
-group: number  
-starRating: number  

## Posted Jobs
-title: string   
-pay: number  
-group: string  
-description: string  
-address: string  
-postOwner: string  

The posted jobs table will hold information related to a job that has been posted. Once a user accepts a posted job, the data from the posted job will be added to the Accepted Jobs table and then deleted from the posted jobs. This table will be used to populate the Job Posts page. 

Description of attributes:  
title - title of job chosen by post owner.
pay - pay is also chosen by the post owner. This is the amount a user can make from a job if they decide to complete it for the post owner.  
group - a group is something all users have that helps them find jobs they will be interested in. The post owner will chose a group which will make the post show up first on the Job Posts page of users that have that group.  
description - basic description of what the job involves.  
address: - address of job. Used to populate Job posts page by showing jobs that are close to the users current location.  
postOwner - username of person who posts the job.  

## Accepted Jobs
-postOwner: string  
-worker: string  
-title: string    
-pay: number  
-group: string  
-description: string    
-address: string  


## Conversation
* title: string
* jobSeeker: string
* jobPoster: string
* date: number
* day: string
* time: number
* search: string
* body: string


## Messages
* title: sting 
* name: string
* date: number
* day: string
* time: number
* preview: string


# 6. Queries