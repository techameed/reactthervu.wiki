# Problem Statement:
    To view and edit the Course with respective Subcourse.

# Events :
##  Event 1 : **onload**
   
##  Jobs to be Done:

*  Display a dropdown, the filter contains the list of **course** which is given in CoursePage.
*  The filter is used to **select a course** for respective subcourse.
*  Display a **configure** button,on clicking the button it navigate to configure Evaluation sheet.
*  Display a **Grid**  with columns such as Courses, Subcourses and Action.

## Implementation Plan:
	            
1. Import Dropdown, Grid and Button component from Control folder. 
2. Create a ManageSubcourse.js as a class based component to manage state and handle events.
3. In state, it manage Courses, Subcourses, gridData 
4. In **render()**, Pass a labelValue to label component 
  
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
8. In **ComponentDidMount()**,

       * Get Courses and Subcourses from database if exists using Axious call

       * Set Courses and Subcourses in state 

       * Populate the data to Grid 

       Example: `<Grid config={gridConfig} data={gridData}/>`
9. The Grid contain fields such as **Course**, **Subcourse** and **Action**.


## Sequence Diagram:
[![onload](![onloadManageSubcourse](https://user-images.githubusercontent.com/63391496/85262193-1260a980-b48b-11ea-9055-bf98a55a8690.png))]


##  Event 2 : **onChange**

##  Jobs to be Done:

*  Select a **course** for respective subcourse from a dropdown.
*  Click **Configure button** 
*  Display **Courses**, **Subcourses** and **Action** fields in Grid.

## Implementation Plan:

1. Select a course from dropdown by invoking **onSelectCourse()**
2. In **onSelectCourse()**, will get a value and set in state using setState
3. After the **selection of course**, on clicking the configure button will invoke onConfigure() which handles navigation 
   to configure Evaluation sheet.
4. Get the configured **courses**, **subcourses** from configure Evaluation sheet.
5. Display Courses, Subcourses and Action columns in Grid.
6. The Grid contain fields such as Course, Subcourse and Action.
7. The course field contains the courses, **selected from the dropdown** filter.
8. The Subcourse field contains the subcourses for particular courses which is configured in configure Evaluation sheet.
9. The Action field contains **edit link** for editing and status of the configure Evaluation sheet 
10. Populate the Courses and Subcourses from state in Grid component

## Sequence Diagram:
[![onChange](![onchangeManageSubcourse](https://user-images.githubusercontent.com/63391496/85262177-0aa10500-b48b-11ea-83d4-7567a3655ad0.png)]

##  Event 3 : **onClick**

## Possibilities-1
    ConfigureButton is clicked

##  Jobs to be Done:
  * Clicking a configure button
  * Navigate to Configure Evaluation page

## Implementation Plan:
1. Import Link from react-router-dom
2. Import ProtectedRoute from routeconfig
   Example: `<ProtectedRoute path="/ConfigureSubcourse" component={ConfigureSubcourse} />` 
3. Prepare a edit Link
4. Set '/ConfigureSubcourse' in Link attribute
   Example: `<Link to='/ConfigureSubcourse'>Edit</Link>` along with data through props 
5. pass a data along the link

## Possibilities-2
   Edit link is clicked

##  Jobs to be Done:
  * Clicking a Edit link
  * Navigate to Configure Evaluation page

## Implementation Plan:
1. Import Link from react-router-dom
2. Import ProtectedRoute from routeconfig
   Example: `<ProtectedRoute path="/ConfigureSubcourse" component={ConfigureSubcourse} />` 
3. Prepare a edit Link
4. Set '/Configure' in Link attribute
   Example: `<Link to='/Configure'>Edit</Link>` along with data through props  
5. pass a data along the link

## Sequence Diagram:
[![onEdit](![onEditManageSubcourse](https://user-images.githubusercontent.com/63391496/85262244-24dae300-b48b-11ea-8203-5073689cfda2.png))]

#  Possibilities:
### Event: OnFilter()
**possibilities:**
       1.selected a course in filter
    
          1.1 course list is provided
    
        1.2 course list is not provided 
				
###  Event: OnConfigure()
**possibilities:**
       1.selected a configure button
        
       1.1 Navigate to configure Evaluation sheet

### Event: OnEdit() 
**possibilities:**
      1.selected  a edit link 
       
        1.1 Navigate to configure Evaluation sheet
      
       2. selected a edit link with status as In progress
       
         2.1 Navigate to configure Evaluation sheet with partially filled data submitted as draft.



