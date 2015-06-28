# tl;dr

A new repository and domain has been created to better focus on
hackathons:

+ https://github.com/FirstToDisclose/OnlineHackathon
+ http://onlinehackathon.com/

# Background

At the last weekly hack night we covered some of the restructuring of
First to Disclose to better support hackathons.


At a high level we also talked about a long-term plan for the
application:

- Project disclosure
- Hackathon support
- Project Reviews
- Polling infrastructure
- Users/Collaborator in Teams
- Collaboration Scoring
- User Analytics
- Team Recommendation in Hackathons
- Collaborator Recommendations for Projects
- Collaborator Marketplace and Recommendations

As part of this we discussed what was needed to split First to Disclose
to make it more amenable to just supporting Hackathons under the
onlinehackathons.com domain.

# Discussion

## Hackathon Workflow

The following was the essential workflow for a participant in a
hackathon: 

1. Start
2. Proposal
3. Team formation
4. Project review 
5. Presentations
6. Wrap

[https://c1.staticflickr.com/1/341/19075134336_0635439f70_k.jpg]

## Competitive Analysis

There was some concern that we're duplicating existing functionality for
application (either for project disclosure or hackathons).  This may not
be too much of a concern since we're building out the tools to support
two larger goals: 

- Collaboration Scoring/Analytics
- Collaborator Marketplace

There are several applications that would mirror what we're building: 

- http://challengepost.com/

## Objects

- Individual (Profile, Collaborator)
- Team
- Project (+Workspace)
- Time/Schedule (e-mails, notifications, polling)
- Polling
- Analytics

[https://c2.staticflickr.com/4/3913/18913618090_3ff9bb9fb5_k.jpg]

## User Stories

- Create Hackathon (non-primary flow for most users)
- Create Project
- Vet/Vote Projects
- Add Collaborators
- Work
- Review 
- Hackathon Privacy 

[https://c1.staticflickr.com/1/416/18913679598_a4cfe94ff5_k.jpg]

## Implementation 

We've some functionality that is currently in firsttodisclose.net (FD)
that would need to be migrated to onlinehackathon.com (OH).  The
following lists the expected architecture once OH completes:

### FD: firsttodisclose.net

+ Users (authentication + Admin role)
+ Innovations
+ Tags
+ Collections

- Reviews
- Authorization

### OH: onlinehackathon.com

+ Event (FD: Collection + Start Time + End Time)
+ Project (Title, Description)
+ Team
+ Workspace
+ Review (from FD)
+ Authorization (from FD)
+ Authentication Provider (if integrating with FD)
+ Schedule 

[https://c1.staticflickr.com/1/345/19075130286_194edc0e51_k.jpg]
