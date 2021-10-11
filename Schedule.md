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