**Problem Statement:**
	
Create a left panel it should be static for all other pages in thervu application
* Master data must be collapsible and others are non collapsible menus
* Master data has a inner icons or images
* Inner menus should not have any icons or images 

**Jobs To Be Done:**

* To create a dynamic left side panel 
* It should have collapsible and non collapsible menus in it
* Each menus should perform an action

**Possibilities:**
	
* On clicking the hamburger menu ( left side panel ) should move right to left
* After left side panel is moved it should be display only the icons
* Menus in the left panel will perform an action according to functionalities
* But logout menu will help to exit from the application
* Other than the menus if we click the empty space it will not change anything in page
* If admin login to the application, all the menus will be displayed as their left panel 
* If evaluator logins,they can only view the evaluate and logout as their left panel
* If trainee logins,they can only view the view evaluation and logout as their left panel
	

**Implementation Plan:**

1. **_To create a dynamic left side panel_** 

* Folder Name -  **menu**
* **LeftSidePanel.Component.js**  file should be maintained in the **menu **folder as a function component 
* **LeftSidePanel.Component.css** to maintain styles for the left side menus
* Left panel which occupies 20% of width and 85% of height
* Each menus in left panel should change its background color and text color when it gets hover & clicked 
 
   **// seperate function component**
    const LeftPanelAdmin = (props) => {
    
      return(
         <div className="sidenav">
            <button className="dropdown-btn">Master Data</button>
            <div className="dropdown-container">
                /* Inner sub-menus*/
                <a href="#">Course</a>
                <a href="#">Evaluation Parameter</a>
                <a href="#">Evaluator</a>
                <a href="#">Trainee</a>
            </div>
      );
   }
     **// seperate function component**
     const LeftPanelTrainee = (props) => {
    
      return(
         <div className="sidenav">
                <a href="#">View Evaluation</a>
                <a href="#">Logout</a>
         </div>
      );
   }
     **// seperate function component**
     const LeftPanelEvaluator = (props) => {
    
      return(
         <div className="sidenav">
                <a href="#">Evaluate</a>
                <a href="#">logout</a>
            </div>
      );
   }

_  According to the users login rights the component will render in App.js file_

2. **_It should have collapsible and non collapsible menus in it_**

* Master data menu is collapsible to show the inner menus
* Inner menus will maintained as a un-ordered list below the Master data 
* Inner menus will appear when the dropdown button is clicked* 
* Other four menus are non-collapsible 
* These things are also will maintain in the  **LeftSidePanel.Component.js** file
* Inside the return scope create a div element it should be like wrapper, all the menu contents must be inside this wrapper and its placed in next to each other.
* Inside the div each menu is binded with the respective logo (for that logo use material ui icons or other images).

**_Dependencies_**
* react/icons for rendering icons in my project

