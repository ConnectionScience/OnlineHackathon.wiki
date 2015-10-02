Some of the initial notes on the Online Hackathon system (for core
objects and flows) are available in 
# Background 

  https://github.com/ConnectionScience/OnlineHackathon/wiki/Code-for-Boston:-Weekly-Hack-Night:-2015-06-23-Notes

## Action

I wouldn't spend to much time reviewing but instead just look at the
core participant and hackathon adminstrator flows as noted below. 

## Example Workflow
Example Workflow:

1. Hackathon Admin Creates Event
   http://localhost:3000/collections
   https://www.flickr.com/photos/jwalsh_/21902594941
   
2. Hackathon Admin Sent Invite Link (-2w)
   http://localhost:3000/collections/6
   
3. Participant Logs In and Join Event
   http://localhost:3000/users/sign_in
<lets say there are 40 who sign up>

4. Hackathon Admin Sent Proposal Link (-1w)
   http://localhost:3000/collections/6

   <send invite to the people who signed up>

5. Participant Proposes Proposal
   http://localhost:3000/innovations/new
   https://www.flickr.com/photos/jwalsh_/21704873660

<Over the course of this week period there may be 7 proposed projects>

6. Hackathon Admin Send Hackathon Start Link (0h)
   http://localhost:3000/collections/6

7. Hackathon Admin Send Event Proposal Interest Start + Link (2h)
   http://localhost:3000/collections/6


8. Participant Expresses Interest
   http://localhost:3000/collections/6
   https://www.flickr.com/photos/jwalsh_/21704873640

9. Hackathon Admin Send Event Proposal Interest Ending (3h)

10. Hackathon Admin Create Schedule of Events (4h)
    http://localhost:3000/collections/6
    https://www.flickr.com/photos/jwalsh_/21270204154

<Admin is ADDING a time indicating when the proposed session/meeting/project will happen and the participants are those who selected interest>

11. Hackathon Admin Sends Schedule for Participants (5h)
    http://localhost:3000/collections/6
    https://www.flickr.com/photos/jwalsh_/21902829671


12. Hackathon Admin Starts Hangout for Scheduled Events (6h)
    (HOA send the corresponding invite email)
    https://www.flickr.com/photos/jwalsh_/21902594681

<Note: For step 12 we don't need to engineer starting the Hangout Session because that is a duty of a person.  The system needs to be engineers to create the button as shown in the screen shot and a person will be responsible for invoking the Hangout OnAir at a given point in time >
