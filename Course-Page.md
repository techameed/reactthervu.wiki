# PROBLEM STATEMENT:
1. To design the course page of an application to add courses

## JOBS TO BE DONE:
1. Import textbox from controls folder in which user can give course name
1. Import button from controls folder and name it as "Add" Button
1. Import Grid from controls folder and name the two columns as course and actions 
1. Course column consists of course names and Actions column consists of edit and delete icon
1. When add button is clicked after giving course name, the course should be prepopulated in the course table
1. When no courses are added, the page should display "Nothing to Preview" in the course table 

### POSSIBILITIES
1. User can give CourseName in alphanumeric 
1. User can give courseName in UpperCase
1. User can give CourseName in LowerCase

### IMPLEMENTATION
//import required dependencies for this component

import Grid from '../controls/Grid/Grid.js';

import Input from '../controls/Input/Input.js';

import ButtonComponent '../controls/ButtonComponent/ButtonComponent.js';

import Classes from 'CoursePage.module.css';

class CoursePage extends React.Component {

       constructor(props) {		
          super(props);

           this.state = {
              courseName: " ",
              courseNameError: " ",
              existingCourse: []
           }
       }

       onChange = (event) => {  
           this.setState({courseName: event.target.value});      		
       }

       resetCourse() {
             this.setState({
                  courseName: " "
             });
        }

	  validForm() {
           let courseName = this.state.courseName;
           let courseNameError = this.state.courseNameError;

       	   return (
	             if(courseName.length > 0) {
                       if(courseName.match(/^[a-zA-Z]+$/)) {
                       //Enables the button
                       } else {
                      //pop up message as "use only letters"
                      }
                  } 
             );
        }

        onSubmit = (event) => {
              const isValid = this.validForm;
              if(isValid) {
               //if condition gets satisfied, it gets and stores the course to a variable
               let existingData = [this.state.existingCourse]  
               //here we will push the newly added course to the grid
               //clears the textbox
               this.resetCourse();
             }
        }
            
       render() {
	  const isEnabled = this.validForm();
          return (
            <div>           
                <form onSubmit= {this.onSubmit}>
	              <input type="text" 
   		             placeholder="Enter Course Name"
                             onChange={this.onChange} 
		             value={this.state.courseName}/>
                <Button disabled={!isEnabled}>"Add"<Button>
                <Grid columns={columns} existingData={this.state.existingCourse}>
                </form>
            </div>
         )
       }
}

export default CoursePage;

