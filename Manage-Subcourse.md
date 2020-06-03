# Problem Statement:
    To view and edit the course with respective subcourse.

# Events :
##  Event 1 : **onload**
   
##  Jobs to be Done:

*  Display a dropdown, the filter contains the list of **course** which is given in CoursePage.
*  The filter is used to **select a course** for respective subcourse.
*  Display a **configure** button,on clicking the button it navigate to configure Evaluation sheet.
*  Display a **Grid**  with columns such as Courses, Subcourses and Action.

## Implementation Plan:
	            
1. Import Dropdown, Grid and Button component from control folder. 
2. Create a ManageSubcourse.js as a class based component to manage state and handle events.
3. In state, it manage Courses, Subcourses, gridData 
4. In **render()**, Pass a labelvalue to label component 
  
   Example: `<label>` value = **Create a Subcourse for** `<label/>`

5. From Course Page, it receives the courses list,the values in the list are given as **option** for Dropdown component
  
   Example: `<`DropDown options={option} value={selected course} onChange={function} `/>`

6. **Button configurations** are passed through props to button component   
  
   Example:const button = { 
                            name:'Configure', 
                            isPrimary:true,
                            onClick: {function} 
                          }   

7. **Grid configurations** are passed through props to grid component 
8. The Grid contain fields such as Course, Subcourse and Action.


## Sequence Diagram:

![onload](http://www.plantuml.com/plantuml/png/dPNDRjim3CVlUGeY5tT0rXOxQi3GDjd7XdOOa6FRWsenZb1PClInjWloxXDDBMcCneS9Y2o9Vv8_atPy4QBqCRK6d3LEgXjfPOFBz52xv0DE9j94c1jTFyB013TeqmJoM6g52o-VqCFxJwzt8WTTei4walQauWYm2r6zUyF_cmxH-PVitAMmFgdEZdWL7RaCo0JKpeReKvq5lLQQE1GDDJI6chTZUvGH8KIQLyv3Imfj6u36QmLhb0hzcP9HKewLRfANKJjxPsSG-cgWclV1mccV6QqwIkcp4KS15zvr2_Ta1OIiBIaXhhrBpHgwR0qxT-ioizVDEe9RxJn105S3N4UWUR-1Eplb764gu1Ro7c3wG_wMqrc_N5nDwNfFqtQCxwlNwe2DItC024S8oPVeYcS68Gw2ooScjVQdR55KfPhLZ0ojxBhSZNbl5rLTR4Jz88EksJ0l0GaVDlqCi3BulDH_K9oVVZYVbSE8p_7Iw8PYeOteAxPiyxpDI_O-uCdt3pqJMOP0uLznECvHg89r16mCRHpkigOUitB89b_RT62fY3uX7x6TCQzrYAAakwNhW1aW1VoiTFnUvnYmaYRW3FRcG-6rjeyWO9-AXyd7d0vAhc6UCf8tsRqgwFjHIsEkPFqem5c2ER1JcGQhUnQCjQKa7s_DM7Cu6_tknrwSgnIZ-u_NclsW_0lkjxb9J6xvEL2AYPGEyi6W4bNV8pxKuPVNhVGlOaCzsNwaGsVxBy6NPFd1sApAggyUQSeT4V4aJvEBFANM_0K0)


##  Event 2 : **onChange**

##  Jobs to be Done:

*  Select a **course** for respective subcourse from a dropdown.
*  Click **Configure button** 
*  Display** Courses**, **Subcourses** and **Action** fields in Grid.

## Implementation Plan:

1. Select a course from dropdown by invoking **onSelectCourse()**
2. In **onSelectCourse()**, will get a value and set in state using setState
3. After the **selection of course**, on clicking the configure button will invoke onConfigure() which handles navigation 
   to configure Evaluation sheet.
4. Get the configured **courses**, **subcourses** from configure Evaluation sheet.
5. Display Courses, Subcourses and Action columns in Grid.
6. In **componentDidMount()**, 
       * Get courses,subcourses from database
       * Store in **coursesDetails** variable
       * Set courses and subcourses in state
6. The Grid contain fields such as Course, Subcourse and Action.
7. The course field contains the courses, selected from the dropdown filter.
8. The Subcourse field contains the subcourses for particular courses which is configured in configure Evaluation sheet.
9. The Action field contains edit link for editing and status of the configure Evaluation sheet 



10. On clicking the link,it navigate to configure Evaluation sheet for editing course, subcourse and 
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




### Event : **onChange**
![onChange](http://www.plantuml.com/plantuml/png/fP71JW8n48RlFCNSkE0Bc61G9CI3NZPw7zfXQUXEIJi53poyqsMj1D6OsDjqvlyc_p-p91WbTnu2cmroIy_8s5AJLoRac6W4-gPJRR-XppJlP_HZ1CDxJHJXvWukT70BYJmPWQ5Unz31Ommx6mxyJVsGHGAhAB3npcnXR0AlNPiZZM7LDoUCUzUY44W0fdU1dIwif86WhFcdSh57dr5Su6P394f_EKFK1K1r3b8PhCoVIDVzBgcQHRQGj7LctQ3tApJR2hy4A7CPdLLGeo3Pq01BbJQKaGovFTa9E8PM9JtoU3oUq5yNMrWdZjk_NUjf3RaqJ_6JIi4xtfOTzwRFnWIVEvxyPa0n0WVdFPmTwsgC_yoPYZMoCB-MTu6Ks291tbaKiiL58cb4Yz6CsEREVm00)