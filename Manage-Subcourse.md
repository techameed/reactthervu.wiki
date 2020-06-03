# Problem Statement:
    To view and edit the course with respective subcourse.

# Events :
##  Event 1 : **onload**
   
##  Jobs to be Done:

*  Display a dropdown, the filter contains the list of **course** which is given in CoursePage.
*  The filter is used to **select a course** for respective subcourse.
*  Display a **configure** button,on clicking the button it navigate to configure Evaluation sheet.
*  Display a **Grid**  with columns such as Courses, Subcourses and Action

## Implementation Plan:
	            
1. Import Dropdown, Grid and Button component from control folder. 
2. Create a ManageSubcourse.js as a class based component to manage state and handle events.
3. In state, it manage Courses, Data as empty array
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

##   Sequence Diagram:

### Event : **onload**
![onload](http://www.plantuml.com/plantuml/png/dPLDJzmm48Rl-oj6Umb8Mq0zkb85xFQZ5LILzWWSJ3B9MZXsv8y2NUr_xqni5XAnETGINjllEpEFxIIS-o1TYAq6QxILrRKqii5rl2zjT1vdCwa3BBKg7s0amJMQE0DgQrNXoib7TF3XyzkPeAHhr5W6zXuLAGFiKnJ7xyH_LpvOzqp1NVIRe-BqG5JsSSY8J41fZGykbcJelLA7iMdiuJRsl9_ReGm8Fd1VMmSjEvHfe7Asg-oZER9TK9JzU75h0DikF4FZL0KRb1Mwqqe6oTLhrKGdsNbh5d0VGx1ckBu0TCwwQ_IU6Fn9puccEhWdHo9ERcT5Z2jY5E39cyj1s3WRcmrqfFfzkB61Kgfc4y3M-qWGaCuEqZPfleLRCqyr_5p03T0SOFvJ_f7pHJzSNSxvzuwxtHJVDpge0LiwhW4W723aMARBaGn2zHYELdHipI_PeYYM2RHOiD3AhgExM_QwACeNZQHxwLMPX6LEoFYmvPvQhV5fhVwYE3lvUCO1t08-XGkj6iw59g0hahAZVaV353tWeVr3pyJA6CY_74xASn0gOnq0cqARXhie-OwJSymctshA9wi8Bc9QIdh2l58-Y5pkXdz7p03HuvTAXHybvO1QQeyBU9M7nYjb7a30lbHkcfPJESYrndLoYqvJU97HNrifjRwKvGD_k1XceFCnZKPtoJ1rBRdurDLCNqwgndztKo_E9Ny__kErJd6GlvdxALzI8ZVfEQYgWcVA_tQgbUvPRFdqTvzuqPh-FyJNQD8ZiAtpYAc1FPcTsMRKpSwfYwt-1m00)









7. After the selection of course,On clicking the configure button,it navigate to configure Evaluation sheet.
	
               
        
                * The Grid contain fields such as Course, Subcourse and Action.
        
                * The course field contains the courses, selected from the dropdown filter.
         
                * The Subcourse field contains the subcourses for particular courses which is configured from configure 
                  Evaluation sheet.
        
                * The Action field contains edit link for editing and status of the configure Evaluation sheet 
        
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




### Event : **onChange**
![onChange](http://www.plantuml.com/plantuml/png/fP71JW8n48RlFCNSkE0Bc61G9CI3NZPw7zfXQUXEIJi53poyqsMj1D6OsDjqvlyc_p-p91WbTnu2cmroIy_8s5AJLoRac6W4-gPJRR-XppJlP_HZ1CDxJHJXvWukT70BYJmPWQ5Unz31Ommx6mxyJVsGHGAhAB3npcnXR0AlNPiZZM7LDoUCUzUY44W0fdU1dIwif86WhFcdSh57dr5Su6P394f_EKFK1K1r3b8PhCoVIDVzBgcQHRQGj7LctQ3tApJR2hy4A7CPdLLGeo3Pq01BbJQKaGovFTa9E8PM9JtoU3oUq5yNMrWdZjk_NUjf3RaqJ_6JIi4xtfOTzwRFnWIVEvxyPa0n0WVdFPmTwsgC_yoPYZMoCB-MTu6Ks291tbaKiiL58cb4Yz6CsEREVm00)