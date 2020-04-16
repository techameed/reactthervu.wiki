## Problem statement :
    To create a header page it should be static for all the pages in thervu application.
## Jobs to be done :
    - create a functional component.
    - create a wrapper for header, all the header contents must be inside this wrapper and 
      contents are placed next to each other.
    - create the wrapper for side drawer it contains logo,project name.
          * create the logo content on left side of side drawer wrapper.
          * create a project name content next to the logo.
    - create a wrapper for nav bar it contains hamburger, current logged in user name.
          * create a hamburger icon content next to project name.   
          * create a current logged in username content in right side of nav bar wrapper. 
## Possibilities :
    1. should able to expand side drawer and compress the nav bar.
    2. should able to compress side drawer and expand the nav bar.      
    3. Displaying the user name dynamically. 
          
## Implementation Plan : 
### files creation :
        create a js file for header in header folder and name it as header.component.js
        create a css file for header in header folder and name it as header.css
### create a functional component :
        create header of type const and initialize the header to function which accepts
        props as parameter and return jsx and export default as header.
### create an array : 
        - create an array name it as projectNameClassName for giving project name 
          css class names dynamically, initially side drawer is extended so make a 
          first value of array as project-name-content .project-name-content class
          contains horizontal translate 0 and transform 1s
        - create an array name it as navBarClassName for giving nav bar css class names 
          dynamically, initially nav bar is compressed so make a first value of array
          as nav-bar.nav-bar class contains width 84% of header, 1% of border left,
          horizontal translate 0 and transform 1s.
### push a value to an array conditionally : 
        - Get the props.isCloseSideDrawer and check if it's true then push a values to 
          projectNameClassName and navBarClassName arrays.
              * push the value to an projectNameClassName array like close.close css 
                class contains decrease the horizontal translate, reduce the opacity
                for project name which means overriding translate property of
                project-name-content class.
              * push the value to an navBarClassName array like open.open css class 
                contains decrease the horizontal translate, increasing width for 
                nav bar which means overriding translate and width property
                of nav-bar class.
### create a wrapper for header :
        Inside the return scope create a div element it should be like wrapper, all the 
        header contents must be inside this wrapper and its placed in next to each other
        give css class name of header it contains height 15% of the thervu page and
        100% of width.
### create the wrapper for side drawer :
        create a div element for side drawer wrapper and give a class name as 
        side-drawer contains 15% of header.
        
        create the logo content :
            Inside the wrapper create a div element for thervu logo make it as left of 
            side drawer wrapper,inside that logo div use thervu logo (for that logo use 
            material ui icons or other images) give css class name of logo-content. 
     
        create a project name content :
            Make some space from logo create div element for project name THERVU and give
            css class project-name-content, if isCloseSideDrawer true give close css class
            name using template literal and ternary operator.
### create a wrapper for nav bar : 
        create a div element for nav bar wrapper and give a class name nav-bar, if 
        isCloseSideDrawer true give close css class name using template literal 
        and ternary operator.  
 
    create a hamburger icon content :
        - create a div for hamburger icon, inside that hamburger div use material ui icons or 
          image for hamburger.
        - get the function props.onChangeSideDrawerHandler and set as reference for onClick 
          attribute of hamburger, onChangeSideDrawerHandler is the responsible to change 
          isCloseSideDrawer variable to true or false. Simply inside of function like this
          using setstate method change property isCloseSideDrawer to 
          negotiation of isCloseSideDrawer.    
    create a username content :
        - create a div for current logged in user name make it as right of nav bar wrapper.
        - display the user name by getting props.userName that props current logged in user
          name is given by backend when authentication call goes to backend we will receive 
          an object which contains user details, authenticated session id and role so will 
          store that data in local storage for every api call its needed and from that object
          username will be show to nav bar current logged in user name.   