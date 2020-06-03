## Problem Statement:     
To add the evaluator with  subcourse by the admin.  
   
## Jobs to be done: 
## onLoad:

1.  Create a container Evaluator.js which uses to manage state and handle events. 
1.  Create a child component input.js and courseGrid.js and grid.js. 
1.  The input component receives props from container.
1.  The values from props are set in input .
1.  courseGrid component receives props from container.
1.  grid component receives props from container.
1.  The data gets prepopulated in grid component

## Sequence Diagram:
![Grid](https://user-images.githubusercontent.com/63393934/83602373-14bc9b80-a590-11ea-94be-aa5ebc47de0c.png)

   

## onChange:

1.  Enter a parameter [evaluator name]
1.  Display a coursegrid component with selective course
1.  select a course by clicking checkbox.
1.  click the add button.
1.  Display the entered data and selected data in grid

## Sequence Diagram :
![EvaluatorOnchange](https://user-images.githubusercontent.com/63393934/83601741-c8bd2700-a58e-11ea-8d84-c3b8c8d41d52.png)



## onValueChange

## Sequence Diagram :
![ValueChange](https://user-images.githubusercontent.com/63393934/83602024-5c8ef300-a58f-11ea-9ad5-fe1a53c4c0da.png)



## Validations

## Sequence Diagram :
![validations](https://user-images.githubusercontent.com/63393934/83602078-7fb9a280-a58f-11ea-82e5-d94eb94ce557.png)

   
       
## Possibilities: 

    onAddButton()

1. selected button is add

     1.1  Name is not entered

     1.2  evaluator name is entered.

       1.2.1  name contains alphanumeric values  

       1.2.2  name contains uppercase values

       1.2.3  name contains all in uppercase

       1.2.4  name contains all in lower case
     
     onRemove()

1.  selected button is removed

     2.1  only one parameter row  in grid

     2.2  more than one parameter row in grid

     onEdit()

1.  Selected button is edit

     3.1  evaluator name is provided

     3.2  evaluator name contains upper/lower case values

     3.3  evaluator name is not provided.























   	
          
 

























