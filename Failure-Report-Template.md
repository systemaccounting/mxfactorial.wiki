### Template

    **Summary**: 
    
    **mxfactorial version**: 
    **Project Area**: 
    **Environment**: 
    **Browser & version**: 
    
    **Steps to Reproduce**: 
     1. ...   
    
    **Observed Result**: 
    
    **Expected Result**: 

***
### Explanation  

Each failure report identifies when a use case's observed ≠ expected, and therefore contains:  
a. a **Summary**  (observed result summarized, helpful to write this **after** the observed result is formalized)  
b. the Scene of the Crime  (*where* the failure was produced):  
 * **mxfactorial version**: (e.g 1.0.1 - use 1.0.1 until versioning begins)  
 * **Project Area**: (e.g. webClient, API)  
 * **Environment**: (e.g. local vs production)  
 * **Browser & version**: (e.g. Google Chrome 51.0.2704.84 m)  

c. **Steps to Reproduce**  
d. an **Observed Result**  
e. an **Expected Result**  

**Important**: Include publicly-shared links to screenshots and video captures in **observed** results using [Drive](https://support.google.com/drive/answer/2494822), [Dropbox](https://www.dropbox.com/en/help/20), etc. to minimize the time required by engineers to reproduce & diagnose failures. Referencing screenshots and video captures in **expected** results isn't required, but is helpful to quickly add context to the failure.

***
### Example  

**Summary**: User profile properties missing from Datastore after completing createAccountSequence  

**mxfactorial version**: 1.0.1  
**Project Area**: webClient  
**Environment**: local  
**Browser & version**: Google Chrome 51.0.2704.84 m  

**Steps to Reproduce**:  
 1. `npm start`.  
 2. Navigate browser to landingScreen.
 3. Select the createButton to display the firstTermsOfUseScreen.  
 4. Select the nextButton to display the secondTermsOfUseScreen.  
 5. Select the iAcceptButton to display the firstCreateAccountScreen.  
 6. Insert user, password, and email address.  
 7. Select the nextButton to display the secondCreateAccountScreen.  
 8. Insert first name, middle name, last name, and country.
 9. Select the nextButton to display the thirdCreateAccountScreen.  
 10. Insert street number, street name, floor number, and unit.
 11. Select the nextButton to display the fourthCreateAccountScreen.
 12. Insert city, state, and postal code.  
 13. Select the nextButton to display the fifthCreateAccountScreen.  
 14. Insert country dialing code, area code, and phone number.  
 15. Select the nextButton to display the sixthCreateAccountScreen.  
 16. Insert date of birth, industry, and occupation.  
 17. Select the nextButton to display the seventhCreateAccountScreen.
 18. Select the okayButton to submit the values collected in the createAccountSequence to the Datastore.  
 19. Open https://console.cloud.google.com/datastore.  
 20. Select to display the 'users' entity received from the webClient's createAccountSequence.  

**Observed Result**: Only the user, email, and password properties are present within the newly-stored 'users' entity (video capture: https://drive.google.com/file/d/0B9xlXsaN9dVQV1pla1JULWtsWWs/view?usp=sharing).  

**Expected Result**: All properties the createAccountSequence are collecting values for are present in the new 'users' entity (video capture: https://drive.google.com/file/d/0B9xlXsaN9dVQWEVGR2xsYW53Yms/view?usp=sharing).  