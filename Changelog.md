# CHANGELOG

## 2301-04Jan
1. Age and date of birth fields removed from patient search screen 
1. Improved patient search algorithm
1. Added new cancellation reasons for appointments 
1. Updated the rules for identifying high-risk patients

## 2204-26Dec
1. Fix: medical history syncing broke for some users

## 2116-17Dec
1. Automatically submit PIN when 4 digits have been entered
1. Show Yes/No/Unanswered buttons on medical history questions 
1. Show option to change clinics from the home screen 
1. Ask for confirmation when exiting Edit Patient screen without saving the edited information

## 2052-10Dec
1. Dismiss keyboard while scrolling list of clinics 
1. Highlight search query term when filtering clinics 

## 1991-03Dec
1. Added ability to request a new OTP via SMS, while logging in 
1. Blood pressure values are now editable for 24 hours
1. Demographic data of patients is now editable
1. "Very High" and "Extremely High" BPs are now shows as "High" 
1. PIN entry is now protected against brute force attacks
1. High risk patients are labelled in the overdue list
1. Fix: crash when app was closed before entering OTP, while logging in 

## 1705-10Nov
1. Patient searches with more than 1000 results caused a crash
1. Months in a date were being ignored, when calculating fuzzy age bounds

## 1678-08Nov
1. Patient entry UI was cleaned up; entering a colony is now mandatory.
1. Visual updates to the patient summary and home screen.
1. Patients can be marked as "Dead" on the overdue screen, after which they will stop showing up on the overdue screen.
1. Added option to schedule appointment for one month.
1. Change age search to be more permissive for older patients.
1. Sync frequency has been increased to once every fifteen minutes.
1. Fix: Occasionally certain records did not get synced to the server.

## 1462-16Oct
1. Add a helpful message to the home screen
1. Fix: calling a patient from the overdue list sometimes used an incorrect phone number 

## 1420-11Oct
1. Order facilities alphabetically in lists

## 1377-09Oct
1. Fix: crash on opening patient summary if there was a BP recorded more than 6 months ago

## 1356-07Oct
1. Fix: crash if multiple histories are present for the same patient 
1. Fix: crash if empty systolic or diastolic blood pressure value is submitted 