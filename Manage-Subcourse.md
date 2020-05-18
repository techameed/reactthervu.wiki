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

![onload Manage Subcourse](http://www.plantuml.com/plantuml/png/XP11Ry8m38Nl_HKM5q1Yuzx3X3QaxSA9AnVJc3PQcaIECyQ_NxoXQQsWyo5Iw-yzss-J15boxofq0Y_EDk-mGuyjxVEn2PaJmOvyhg3KtXhQCfw9uU7fxrSDmU_9KIFABkO_3l1hCL_UqB_P984lHHnpwXRpzHtLbLF9QBCQck2JS6uAyCsYap4qPhJ6p6rl9XI29FgU0aElXFKj60xHXBDVX2Ysk2zN1m_KHxb0ozP0HsY8rmO5TVh9jfbHoODVmJ6B13_ylm9Y3hoZbB2bz5X1AVBcxarScZHvZiCZkJeL3ZxGPGBG7J-nZuvWDevw1bDUs-kzDQZVTNMGZaDkEuYbcwRahoMJeLIJ6UedvpzhPFzErsQbeMtAatlt1G00)

![oncahnge Manage Subcourse](http://www.plantuml.com/plantuml/png/fLHDRnCn4BttLunosKiG4iT5GMsJKXK1geZW0Zqutick5STU-IDjbUQ_CsDlJHBQWc2bjlPyl7dpPjnJ7uGBSQt16ja9q-8dOKIByxYGDZgF9q2Vq06ExE3GDEZ8dRzZzwjtC7EsdzbRKuEdM93MB5KBeNCsjXtqvFKbtTX0aAhj0jXboOGQECsJiG_A6fZ05dwOKQxXHpLy1xe3Z3w8ZHYDqt5sFkA_D_nhznA_IwUQ0swl6n748K5uXY7d_cBNeI0jWEXmqIqeF-rGhiH2OmrBeQdURan4jslHzygqKwlZchkx5awiCQ1Br1V2AvbzqqIeXYtRwGltFTQtgXaY0JIQDdJrcp50DWYjMbDN6fUXsf69VvX9qN9WiXiFZY-YKRRGIzQ4fFoPPB5h22vYBcU89G5aHpOTj59N8hcgvCldtC97vKFIXGUNS6e0g2uQ5L9mzCZdAxbVK0gj5qAkQh26lPJA1BS5ePgXne2F2FcMCL8_p6BGu6QNDY6DbedaDgTvWmY9DwSQb-YN5kOyXc3_OPrp7jJ3jWpNII6JcwhEcgRYc_BNJgs5kw-tBCZkBHj9JwtawdqqUJZRvN1Yrf1YCdVcbWwJ2ILz4phYD3riCXH-NpqwxkYuIUvDemmmt9VEhjDhR6Y3VilE4uuEIuFMI6O9bNnqLR18ph4H6zMAW10i6BmBq5Fb0daCjOz-iQ4c1FSwxn03bVcyXrKg0POuy1nOm9z3Ubg1Iopj2zBI9rSHu-nEsUYdGki__MiXg3b1XGu7E7-8vy6XHBN11fI1bZ8IuiF3GnbVMdvbshyRtTKI8Zlp291IGIkpOlJyS46cnpecnwtI6lP6ygH6_oaYCddgRlgKc0p2YZY4s3SYP1KyXdcWoyafcYQkzKy0)