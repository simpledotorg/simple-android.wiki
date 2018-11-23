
## Status
Under discussion

## Context
1. We need to properly QA the app before it is pushed out, because nurses cannot be locked out of the system 
2. We are constantly adding new features, and delivering improvements to the older ones
3. We are constantly discovering and fixing bugs across the app
4. Creating and managing releases by hand is a burden 
5. People outside of engineering find it hard to keep track of what is “live” and what is “on staging” 

## Decisions
* Start a new “release” branch every Monday, which stays in QA mode for the next 5 days
* Release QA’d-over-previous-week build to Play Store on Monday
* Send build-in-QA to a dedicated Slack channel so people can test (getting a build out from Bitrise is cumbersome)
	1. Post release notes so people know what has changed and what is new
	2. If a hotfix is applied, upload updated build and release notes again
	3. GOTO 1
* Write automated E2E tests for the basic happy paths of the app

## Consequences
* Every commit on `master` must be release-ready 
* New features, modifications, and refactors must sit behind a feature-flag till they’re ready to go “live” — this involves some engineering overhead
* If a release window is missed, the feature/fix will have to wait for another week before it can go live.
*  
