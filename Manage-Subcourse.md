## Problem Statement:
	
	To view and edit the course with respective subcourse.

## Jobs to be Done:
	
	     * Create a configureSubcourse.js as a class based component to manage state and handle events.
         
         * Import DropDown component & Button component from control folder. 
         
         * In Dropdown component,filter contains the list of course which is prepopulated from CoursePage.
  
         * The filter is used to choose a course.
 
         * On clicking the configure button,it navigate to configure subcourse sheet.
       
         * Import Grid component from control folder.
         
         * The Grid contain fields such as Course, Subcourse and Action.
        
         * The course field contains the courses, selected from the dropdown filter.
         
         * The Subcourse field contains the suncourses for particular courses.
         
         * The Action field contains edit link, 
    
         * On clicking the link,it navigate to configure subcourse sheet for editing course and subcourse.
	
## Possibilities:

	Event: OnFilter()
		
		possibilities:
			1.selected a course in filter
				1.1 course list is provided
				
				1.2 course list is not provided 
				
	Event: OnConfigure()
		
		possibilities:
		    1.selected a configure button
				
               1.1 Navigate to configure subcourse sheet
			   
			   
	Event: OnEdit() 
	
		possibilities:
			1.selected  a edit link
			
				1.1 Navigate to configure subcourse sheet


	
## Sequence Diagram:
   
      


