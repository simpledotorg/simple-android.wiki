## Pending

- How do Iterations and Backlog work?
- Difference between Feature, Bug, and Chore?
- What is an Epic?
- What is a Milestone?

## Status of cards and corresponding definitions

### Start
- Click on "Start" when you start working on a story

### Finish 
- Click on "Finish" when you have finished working on the story (code complete + unit tests passed). 
- This indicates that the story is "waiting for PR review" 

### Deliver
- Click on "Deliver" when the PR is reviewed and merged to master, _and_ the Play Store "Staging" build reflects your changes

### Accept
- Click on "Accept" if QA passed on the Staging app
- This indicates that the story is ready for production

### Reject
- Click on "Reject" if QA failed on the Staging app 
- Explain why QA failed in the Activity section
- This needs to be fixed and QA'd before it is ready to be pushed to Staging again

### Restart
- Story was "Reject"ed on QA
- You can "Restart" the story and go through the Finish > Deliver > Accept / Reject cycle once again
