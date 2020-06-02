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
### Event : **onload**
![onload](http://www.plantuml.com/plantuml/png/dPLDJzmm48Rl-oj6Umb8Mq0zkb85xFQZ5LILzWWSJ3B9MZXsv8y2NUr_xqni5XAnETGINjllEpEFxIIS-o1TYAq6QxILrRKqii5rl2zjT1vdCwa3BBKg7s0amJMQE0DgQrNXoib7TF3XyzkPeAHhr5W6zXuLAGFiKnJ7xyH_LpvOzqp1NVIRe-BqG5JsSSY8J41fZGykbcJelLA7iMdiuJRsl9_ReGm8Fd1VMmSjEvHfe7Asg-oZER9TK9JzU75h0DikF4FZL0KRb1Mwqqe6oTLhrKGdsNbh5d0VGx1ckBu0TCwwQ_IU6Fn9puccEhWdHo9ERcT5Z2jY5E39cyj1s3WRcmrqfFfzkB61Kgfc4y3M-qWGaCuEqZPfleLRCqyr_5p03T0SOFvJ_f7pHJzSNSxvzuwxtHJVDpge0LiwhW4W723aMARBaGn2zHYELdHipI_PeYYM2RHOiD3AhgExM_QwACeNZQHxwLMPX6LEoFYmvPvQhV5fhVwYE3lvUCO1t08-XGkj6iw59g0hahAZVaV353tWeVr3pyJA6CY_74xASn0gOnq0cqARXhie-OwJSymctshA9wi8Bc9QIdh2l58-Y5pkXdz7p03HuvTAXHybvO1QQeyBU9M7nYjb7a30lbHkcfPJESYrndLoYqvJU97HNrifjRwKvGD_k1XceFCnZKPtoJ1rBRdurDLCNqwgndztKo_E9Ny__kErJd6GlvdxALzI8ZVfEQYgWcVA_tQgbUvPRFdqTvzuqPh-FyJNQD8ZiAtpYAc1FPcTsMRKpSwfYwt-1m00)

### Event : **onChange**
![onChange](http://www.plantuml.com/plantuml/png/fPB1Rjim44Jl-OgvvUByW84KIPqqwA55KQ6zC-H89aoHBhcqS_37bvHSDcdKe41r423jxfiTScwIg2XvT0XURvKV-4bvDR3BZphac7W10DVNfVnTkSpDr5D-NE3yV4kCk7g7F-QmHgAZ5fo_-nX6tCMmD-7eNqs_poB1OrtNS5RlSAc3x-sG8o_nE1LNNXtie8IG0CydmRu8Dj9CgApDhydxWt9PYGs-sv9Iw9-V8Pe0sFgGQcDZ_fMqwFU1pQpo1cagDUktJpRaj57EDRnoJUeLhYXqZ0UhkOO91NsdHBNkSsbXZpMwh3LJmXNotbIldTJtqSeMaPhsG8CNDBf4f30IE-iDGezUMPSZMyUNui2cPRqFSs_H-yeVcKccQPgth3r4Qr1MfK2sn5n8BuyjjMrNi1v3j3FoT3hDwD_Hl3TMh1_-BPOVU-HQd7F6CWfd_QvgtEef13guFFhLMmOAHd2qpk5PAXVpyf-1OhL6WyrIi2g42IhoVDUckaYKwSelRkXD7jrF)