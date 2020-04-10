### Problem Statement:
	To write routing configuration for application	
### Events:
	1. on-login
	    POSSIBILITIES
	        1. If User login with correct credentials 
		    PREREQUISITES
		        Link, Path
		    JOBS TO BE DONE
		        1. Create a link with path
			2. Prepare route 
			3. Map path route with path in link 
			4. If link is clicked, it will directs to corresponding user page
		2. If User login with wrong credentials
		    PREREQUISITES
		        Link, Path
		    JOBS TO BE DONE
			1. Create a link with path
			2. Prepare route 
			3. Map path route with path in link 
			4. If link is clicked, it should redirects to login page				
	2. on-click
	    POSSIBILITIES
	        1. If user clicks any link in a page
		    PREREQUISITES
		        Link, Path
		    JOBS TO BE DONE
			1. Create a link with path
			2. Prepare route 
			3. Map path route with path in link 
			4. If link is clicked, it will directs to path specified
	3. on-change
	    POSSIBILITIES
                 1. If user tries to change URL path to undefined path
	             PREREQUISITES
		         Link, Path
	             JOBS TO BE DONE
		         1. Change URL path to undefined path
			 2. Should display error message as 'Page not found'
	         2. If user tries to change URL path to defined path for which they don't have access
                     PREREQUISITES
		         Link, Path
	             JOBS TO BE DONE
		         1. Change URL path to denied path
			 2. Should show alert message as 'You are not authorized user!'
                 3. If user tries to change URL path to defined path for which they have access
                     PREREQUISITES
		         Link, Path
	             JOBS TO BE DONE
		         1. Change URL path to path for which they have access
			 2. Should route to corresponding page




	

			
	