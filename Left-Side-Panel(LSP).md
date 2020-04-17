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

* creating Menu folder to maintain my components and container
* create  a container SideDrawer.js as a class component to maintain my state
* create a component SideMenus.js and SideDrawer.css files 
* SideDrawer panel should have both collapsible and non-collapsible menus

*** In  SideDrawer.js file **

      import React, {Component} from 'react';
      import { FaRegEye, FaDatabase } from "react-icons/fa";
      import { IoIosSettings, IoIosLogOut } from "react-icons/io";
      import { GoChevronLeft } from "react-icons/go";
      import { MdTagFaces } from "react-icons/md";
      import "./LeftSidePanel.css";
      import {LeftPanel} from ./Menu/SideDrawer.component.js;
      
      
      import React, {Component} from 'react';
import { FaRegEye, FaDatabase } from "react-icons/fa";
import {  IoIosLogOut } from "react-icons/io";
import { GoChevronLeft } from "react-icons/go";
import { MdTagFaces } from "react-icons/md";
import "./SideDrawer.css"
import  SideMenus from "../Menu/SideMenus.js";
      
// IoIosSettings,   
      class SideDrawer extends Component {
        constructor() {
           super();
           this.state = {
             admin : [
                { name: 'Configure Subcourse', icon: FaRegEye },
                { name: 'View Evaluation', icon: FaDatabase },
                { name: 'Assign Evaluator', icon: MdTagFaces },
                { name: 'Logout', icon: IoIosLogOut }
                 ],
            trainee : [
                     { name : 'View Evaluation' }, 
                     { name : 'Logout' }
                   ],
            evaluator : [
                       { name : 'View Evaluation'}, 
                       { name : 'Logout'} 
                     ],

            changeIcon : [
                   {icon : MdTagFaces}
            ],
         
            showmenu : false,
 
        };
     }

        showMenu = () => {
            
            this.setState({ showmenu: !this.state.showmenu }
            );
        }

        render() {
         return(
           <div className='drawer'>
               <div className="Collapsive-menu">
                    <FaDatabase className="android-icon"/> 
                    <span className = "mainmenu">
                    Master Data
                    <GoChevronLeft className="arrow-icon" onClick={this.showMenu}/>
                    </span>
                </div>   

                {
                  this.state.showmenu
                 ? (
                  <div className="dropdown-content">
                        <ul >
                            <li><a href="#">Course</a></li>
                            <li><a href="#source">Evaluation Parameter</a></li>   
                            <li><a href="#">Evaluator</a></li>  
                            <li><a href="#source">Trainee</a></li> 
                        </ul>
                   
                 </div>
                 )
                  : (
                    null
                 )
              }
               
             <SideMenus admin= {this.state.admin}/>
           </div>
         );
        }  
      }

      export default SideDrawer;

* **In SideMenus.js file**

       const menus = (admin) => {
        
       return(
            admin.map(tab =>(
            <div className= 'menu'>
              <tab.icon className= "menu-icon"/>
              <span className="sidebar-menu">
                <a href="#services">{tab.name}</a>
              </span>
            </div>
            ))
        )
     }
   export default menus; 
       
* **In SideDrawer.css**

     .drawer {
        width: 200px ;
        height: 100vh;
        background: black;
        color: white;
     }
 
    .menu {
        padding-left: 1rem;
     }

    .menu-icon{
       color:white;
       width: 40px;
       height: 40px;
       float: left;
       margin-left: 0px;
       justify-self: space-between;
    }

2. **_It should have collapsible and non collapsible menus in it_**

* Master data menu is collapsible to show the inner menus
* Inner menus will maintained as a un-ordered list below the Master data 
* Inner menus will appear when the dropdown icon is button is clicked* 
* Inner menus also will maintain in seperate const subMenus variable
* Like wisw icons also maintians in seperate const logo variable 
* Other four menus are non-collapsible 
* These things are also will maintain in the  **SideMenus.js** file
* Inside the return scope create a div element it should be like wrapper, all the menu contents must be inside this wrapper and its placed in next to each other.
* Inside the div each menu is binded with the respective logo (for that logo use react-icons or other images).


