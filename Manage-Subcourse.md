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

![onload](http://www.plantuml.com/plantuml/png/dPHDRzim38Rl-HL4Bkw0h2rsr82XRRAF3Uqm8CSk1yQM7I6oPEXZRHValqyqXQGn6Xyce8gazoNvgBHzumEw45iDrcYBrGCQREGohaiRdPUJ2Ue0SwtABGmaU90cJY2DfQhamk6JTF3-q-kTI4cNKiioaFUYu0nmI56yUoF-c_B1kfSKt4M_kIYkpaHb7uKCo0IKrlZWOfaClHTr69g67Xf3pzkvdSGWmGUQQ-kW9OSo3R33py2JEwyRfwe51hpiYqXJdGLoIPIZB0jdkuLzCW9yyj8DQjL0s3WRcmrqIVM7S6CJdbFD9e2j3v4WW2yEjWlAqdu7lyqququ5F4BQ0qn_u1-SplhbucvAlokQzcDyNzDTJzYkAWnu2WXd22cMw79a0Y4EWaidEhRc9xPI57C6BMOajDXroZJpNXT5cJMYNgDN9Glpd93mOTVF0BMMpqlrLuhhom_NitmOv7EurQgXND84wGfMzcdUfoL7d_2a-qFFHCeGwF0SS9wpK1dhBDW8sYZSRKazPkUG3LzhohDL11Sb7x7EcFVA1v7BFTBlW1aWUlcvKk5xcN90ZThB6HpbK-EzCbiGS2p5GwTZBWUvrh1E7j7f55vazECeKUixBBVqrI6O4vt-JOFLYWrZRSd5nreptXokHd-hiHVdBePW_-ErvZZ87xp3bfh4v8QVWwfYeafvN6jPYQBl4Hyg_ykf5jsBs55FzX_fq9h-e_yb6dumTdLUxKabJxuH4K_IDBb9KsprFm00)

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
![onChange](http://www.plantuml.com/plantuml/png/VP31IWCn48RlVOh_rXRq1Jn8SPMU567n0QR9T3TiEYd9PEkX3-yQrb1gDRTXldmVp2OfHSq7Zo1DJzBnAmbrtEQT2JacNYmmlu_44VUFk0BmWCIUZMAUzp4Sy1p3qOQJt3aPmy08qXQeAKnQhNzfdx9gaCaMn7Xd1YnDaBthSkGbTcLPPTByh5Pha5W8ZQuZPMY0yAVYI1tNnAoU8lNVoqW-axeWRS-iK_RjGb7BuCeXVOFL-QVfveMsNCz3Of7AgXxBaFSxCaELNmbkErjMQC-pDrNnF4Osx4QsS89MIHavEUcGMCkuMl-NsqPdfyPxE6PFoYNKN8Ggd71oseEjKtWd0uhrV3ulDYms7_mN)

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
![onEdit](http://www.plantuml.com/plantuml/png/TOz1QiD034NtSuf_WFG2MPIK4a8NXKB80QOUnH4PQu8bfTUlHQa3nbcEdlxxcfrQ7is7YYRxmlQP9VTqzE-k-QYK4d1I6l7oYWN25XzdUC2kSdS5JN5KbYjOyDOPDq7NgW-oILYcG_ZUvCozZxI_v-ev0iSBaONPyCErGlAT-sm4Qq_N4vwYzRCF4uXZcSgKZE46ElCma29BWLesLxJpem2F1lnLhFvjEThYT2lPvaBTO6OAdbmsKRYoz52oUDAw-J1omHPVxUOrCdQXVsaSlV36Tah0ZgJuK7y1)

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



