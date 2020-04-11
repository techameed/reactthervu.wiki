## Problem statement :
    To create a header page it should be static for all the pages in thervu application.
## Jobs to be done :
    - create a functional component.
    - create a wrapper for header, all the header contents must be inside this wrapper and 
      contents are placed next to each other
    - create the wrapper for side drawer it contains logo,project name.
          * create the logo content on left side of side drawer wrapper.
          * create a project name content next to the logo.
    - create a wrapper for nav bar it contains hamburger, current logged in user name.
          * create a hamburger icon content next to project name.    
          * create a current logged in username in right side of wrapper. 
## Possibilities :

    1. Expand side drawer(On load) : 
               - create a array name it as sideDrawerClassName and initialize it 
                 with side-drawer.
               - create a array name it as navBarClassName and initialize it with nav-bar.
               - Give the class name of side drawer and nav bar dynamically using 
                 sideDrawerClassName array.       
    2. Compress side drawer : 
           Jobs to be done :
               - Get the props.isCloseSideDrawer for compress the side drawer and expand 
                 the nav bar.
               - if that props.isCloseSideDrawer is true set dynamic css class name for
                 side drawer and nav bar.
           Implementation :
               - create a array name it as sideDrawerClassName and initialize 
                 it with side-drawer
               - create a array name it as navBarClassName and initialize it with nav-bar.
               - get the props.isCloseSideDrawer and check if it's true 
                     * push a class name of close in array sideDrawerClassName which
                       does decrease the translate horizontally for side drawer.
                     * push a class name of open in array navBarClassName which 
                       does decrease the translate horizontally and also increase the 
                       width of nav bar.
    3. Displaying the user name dynamically :
           - Getting the username via props it may give admin,trainee,evaluator name as of now
             three user so three possibilities.

## Implementation Plan : 
### files creation :
        create a js file for header in header folder and name it as header.component.js
        create a css file for header in header folder and name it as header.css
### create a functional component :
        create header of type const and initialize the header to function which accepts
        props as parameter and return jsx.
### create a wrapper for header :
        Inside the return scope create a div element it should be like wrapper, all the 
        header contents must be inside this wrapper and its placed in next to each other
        give css class name of header it contains height 15% of the thervu page and
        100% of width.
### create the wrapper for side drawer :
        create a div element for side drawer wrapper and class name for side drawer will 
        come dynamically (sideDrawerClassName variable) but initially onload expanded so 
        its side-drawer contains width 15% of header and horizontal translate 0.
        
        create the logo content :
            Inside the wrapper create a div element for thervu logo make it as left of 
            side drawer wrapper,inside that logo div use thervu logo (for that logo use 
            material ui icons or other images) give css class name of logo-content. 
     
        create a project name content :
            Make some space from logo create div element for project name THERVU and give
            css class name of project-name-content.
### create a wrapper for nav bar : 
        create a div element for nav bar class name for nav bar will come dynamically 
        (nav-bar) but initially onload is compressed so its nav-bar contains width of 84% 
        of header, horizontal translate 0 and border right 1% .
    
    create a hamburger icon content :
        create a div for hamburger icon, inside that hamburger div use material ui icons or 
        image for hamburger.    
    create a username content :
        create a div for current logged in user name make it as right of nav bar wrapper,
        display the user name by getting via props .