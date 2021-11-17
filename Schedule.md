I want to document the work I am doing over the course of my semester project with HistoryForge


Schedule:

08/31/21
 * The first task I've been given by the Sr Developer on History Forge is to revamp the admin's 'User Management' page. I've outlined my project in this Github repo and begun digging into the source-code around the user page. 

09/02/21
 * I've made my first contribution towards the "Beef up user management page" ticket assigned to me.
PR URL: https://github.com/jass2/historyforge-1/commit/3c21398b5168c8935335014cf976a9a4ccfdabcb

09/06/21
 * Sr Developer gave me some feedback on my first commit, specifically to gut the default search procedure that came from the parent-project of HistoryForge, MapWriter, and to replace it with a Ransack-managed search form to allow for better readability & performance. Search_Form was implemented with the aforementioned search criteria (login, email, role)

Commit link: https://github.com/jass2/historyforge-1/commit/c58f38b20b383dc81653a9a7f36548865ed4a482

09/11/21
 * Search Form has been upgraded to include enabled users, roles are now disabled to the administrator via tooltip. PR created for ticket here:

https://github.com/historyforge/historyforge/pull/40

09/25/21
 * the Previous PR accepted! Long absence due to lack of access to machine. Caught back up in the last couple of days and implemented UID authentication through facebook via OmniAuth. Also began exploring converting .erb frontend rails files to .slim. 

commit with prelim authentication & packed image button listener: https://github.com/jass2/historyforge-1/commit/a64ce57983968912e0cd2c04e433b7350f2582fa

10/11/21

Machine I was completing dev work on was damaged & had to be sent away for repair. The previous implementation of OmniAuth facebook was incomplete since it did not accurately update Facebook API keys during runtime. When diagnosing the problem, I ran down multiple incorrect avenues in the rails framework & am working to resolve the authentication issue. 

commit link: https://github.com/jass2/historyforge-1/commit/6b3eafe002a7da7d41f30b5bee6ec0e43cfb2247

10/21/21

Slow going as of late. Until further clarification, I'm keeping Facebook Key credentials as environment variables instead of attributes in a settings table server-side due to update issues. Marching on, I've had to setup a mock facebook app to catch authenticated users in a test environment to generate fake usernames for new users exclusive to facebook login. Facebook's app vetting requires https & signed certs, so mocking them in development has been a bit of a challenge. For the time being, I've created personal keys with SSL, which will likely need to be replaced once the project hits development with these changes.

An amusing link to an issue I had and overcame: 
https://stackoverflow.com/questions/58802767/no-proceed-anyway-option-on-neterr-cert-invalid-in-chrome-on-macos

commit link:
https://github.com/jass2/historyforge-1/commit/2c2d12054efa306d9c4ba27beea78812c11616e8


** time taken off here for other classes, notably, the beta release of 636 project ;) tests were completed over the course of the first week of november**

11/09/21

Since implementing the Facebook login feature via SSL, I've written up rspec capybara tests in the rails dev environment. These tests took a long time to read through but are very cool since they deploy a chromium browser and you can watch the text execute/interact with the webpage in real time. The current PR for Facebook sign in is pending. Since there are many production environments of HF, it makes sense this ticket needs extra time to make sure it's correct. 

PR link:
https://github.com/historyforge/historyforge/pull/59

11/17/21

Implemented ticket to assign different annotations between map overlays to buildings. Previously all possible map annotations were contained in a single text body field in the building model, I created a new model to assign an annotation between building and map layer. 

commit & PR link:
https://github.com/historyforge/historyforge/pull/65/files
 