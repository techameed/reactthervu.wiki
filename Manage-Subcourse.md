## Problem Statement:
	
	To view and edit the course with respective subcourse.

## Jobs to be Done:
	
	            * Create a ManageSubcourse.js as a class based component to manage state and handle events.
	        
                * Import Dropdown component & Button component from control folder. 
	        
                * In Dropdown component,filter contains the list of course which is given in CoursePage.
	
                * The filter is used to choose a course.
	
                * After the selection of course,On clicking the configure button,it navigate to configure Evaluation 
                  sheet.
	
                * Import Grid component from control folder.
        
                * The Grid contain fields such as Course, Subcourse and Action.
        
                * The course field contains the courses, selected from the dropdown filter.
         
                * The Subcourse field contains the subcourses for particular courses which is configured from configure 
                  Evaluation sheet.
        
                * The Action field contains edit link and status of the configure Evaluation sheet 
        
                * On clicking the link,it navigate to configure Evaluation sheet for editing course, subcourse and 
                  configurations in evaluation sheet. 
   
	
## Possibilities:

	 Event: OnFilter()
		
		possibilities:
			1.selected a course in filter
				1.1 course list is provided
				
				1.2 course list is not provided 
				
	 Event: OnClick()
		
		possibilities:
		    1.selected a configure button
				
                           1.1 Navigate to configure Evaluation sheet
			   
	 Event: OnEdit() 
	
		possibilities:
			1.selected  a edit link
			
				1.1 Navigate to configure Evaluation sheet
            
                        2. selected a edit link with status as In progress
				
				2.1 Navigate to configure Evaluation sheet with partially filled data submitted as draft.


##  Sequence Diagram:

![onload](![onloadManageSubcourse](https://user-images.githubusercontent.com/63391496/83530316-2eff6680-a509-11ea-91d4-596e8c19fc88.png))

![onChange](![onchangeManageSubcourse](https://user-images.githubusercontent.com/63391496/83530292-260e9500-a509-11ea-9807-dc5b1bd7d115.png))