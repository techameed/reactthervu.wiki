## Problem statement :
    To create a header page it should be static for all the pages in thervu application.
## Jobs to be done :
    - create a functional component.
    - create a wrapper for header, all the header contents must be inside this wrapper and 
      contents placed next to each other
    - create the logo content on left side of wrapper.
    - create a project name content next to logo.
    - create a hamburger icon content next to project name.    
    - create a current logged in username in right side of wrapper. 
## Possibilities :
    1. Compress project name : 
           - when hamburger icon is clicked, right side of hamburger will translate to left, it 
             should overlay the project name so in we will see in left side of header (thervu logo,
             hamburger icon) and right side (logged in username).
    2. Expand project name : 
           - when hamburger icon is clicked, right side of hamburger will translate to right, it
             should underlay the project name so in we will see left side of header (thervu logo, 
             project name, hamburger icon) and right side (logged in username).
    3. Displaying the user name dynamically :
           - Getting the username via props it may give admin,trainee,evaluator name as of now
             three user so three possibilities.
## Implementation Plan : 
### Files creation :
        create a js file for header in header folder and name it as header.component.js
### create a functional component :
        create header of type const and initialize the header to function which accepts
        props as parameter and return jsx.
### create a wrapper for header :
        Inside the return scope create a div element it should be like wrapper, all the 
        header contents must be inside this wrapper and its placed in next to each other
### create the logo content :
        Inside the wrapper create a div element for thervu logo make it as left of 
        header wrapper,inside that logo div use thervu logo (for that logo use material 
        ui icons or other images).
### create a project name content :
        Make some space from logo create div element for project name Thervu.
### create a hamburger icon content :
        create a div for hamburger icon, inside that hamburger div use material ui icons or 
        image for hamburger.    
### create a username content :
        create a div for current logged in user name make it as right of header wrapper, display 
        the user name by getting via props .
        

   