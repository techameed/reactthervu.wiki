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

![onload](http://www.plantuml.com/plantuml/png/dPLDRziy3CVl-HH4Bku3v6cB7JLWQ9liPKCx3CYnxO6HP4U8B1bwMTi5-UuJBS5jZCQ72QWiaN-IFubsS-K3kX1R3TPeY-8E3JPo7JVSHkVbR8Owm58hleEH2-waYJD8Ows4N3byaWx-__HsnrBIjTII1zAULJa332cg_zw9_wPyiEub1NVHRy-gYnDHHKSX8p86t1eVNEH9q6jHXx5ehA4nrhoVsqaC4doWkROEMb8eqq1M-0LuKfTruvHOOS07a-pzNKYnpCxplguquYIZIquvYRTojblP9yF09oqTgbODXAspiTb2bxn-23Ss4JlLR0FOUeW41lakm7P1MThluS7Comdc3EuXxG7cF_0tpXVzSdKpf-SZJOSflgzEYIEs2u41Zm7X12754bs9J234GN39ecDhVc8hMLLkirgGeyMkIxrOzdvMyU8ZwWrwnRDZMH8IFkpx6Q3Mydcj_aXsUVxXSb6CGJw7QwqQoYLDaAxAdaEQ3scPeuzuqlcXPoBF66XuDNAUar05woJO1Deat3Md7cVbc0tV-fJFKXPSbDcK_HdpLld0IhbxUewO0QANduKAttdA0JLgBnVmwZuMtYgp0mP3gJ9qCkToK6gDwvGHdKxXLK5_7Horla6-Os0DmHpvwPf6gySic6fBAJxLckdcv6hqzpZruTp44Em_VDOv3ih_m65BJSha9hy7GcGYeJnkj1IiwdkKZSh_Sgf5zyBsr9F3Hp9Qq_yEV8aclnZxkgpwsoDDEH4Hpz8qkqfJRFLV)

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