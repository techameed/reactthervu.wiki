**Problem Statement:**

     To assign evaluator to the individual trainee in selected year and batch

**Jobs To Be Done:**

      * Create a AssignEvaluator.js file as a class based component to manage state and handle event
      * Import DropDown & Button component from control folder 
      * Render the DropDown component in AssignEvaluator.js file as needed for the design
      * The drop-down is for selecting  year, batch, subcourse and evaluator name 
      * Render the Button component in AssignEvaluator.js file for the search and assign button
      * Import Grid component from control folder 
      * The Grid contain fields such as Year/Batch, EmployeeId, EmployeeName, Evaluator 
 
**Possibilities**
    
      * On load
      * Without select dropdowns
      * With select dropdowns

1. **On Load**

    * When admin used to click Assign Evaluator in leftpanel, 
    * The Assign Evaluator page should render in the right side 
    * Each drop-down in the right panel will placed with their respective label of Year, Batch, Subcourse
    * Next to drop-downs button, search button should be placed
    * Every drop-down should display in a row order
    * The grid in the page should be empty below the drop-down
    * Assign button at bottom right side of the page.

2. **Without select dropdowns**

    * If admin used to click the search button without selecting the drop-downs, the search button should be disable
    * The grid should be empty 