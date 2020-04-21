# PROBLEM STATEMENT:
1. To design the course page of an application using React to add courses to the course page

## JOBS TO BE DONE:
1. Create one textbox in which user can give course name
1. Text box must contain a placeholder
1. Create Add button
1. When Add button is clicked without giving course name, an alert should appear to enter the course name
1. Create a course table consists of two columns namely Course and Actions
1. Course column consists of course names and Actions column consists of edit and delete icon
1. When add button is clicked after giving course name, the course should be prepopulated in the course table
1. Initially when no course is added, the course table has to show "Nothing to Preview"
1. Course table must be editable only if either edit or delete icon is clicked
1. When delete icon is clicked, the pop up should apppear as "Do you want to delete this course?" asking "yes" or "No"
1. When yes is clicked, the course should be deleted from the table

### POSSIBILITIES
1. When no courses are added, the page should display "Nothing to Preview" in the course table
1. When User clicks the add button without mentioning the course in the textbox, then it should display "Textbox value can't be empty"

### IMPLEMENTATION
**Filename**: ButtonComponent.js
**Folder**: controls

import React from 'react';

    const ButtonComponent = (props) => {
        return(
             <div>{props.name}</div>
        );
    }
export default ButtonComponent;

import Grid from '../controls/Grid/Grid.js';

import Input from '../controls/Input/Input.js';

import ButtonComponent '../controls/ButtonComponent/ButtonComponent.js';

class CoursePage extends React.Component {

       constructor(props) {		
          super(props);

           this.state = {
              courseName: {},
              courseNameError: {}
           }
       }
	
	canBeSubmitted() {
           let courseName = this.state;
		return (
			if(courseName.length > 0)
                );
        }

       onValidation() {
          let courseName = this.state.courseName;
          let courseNameError = this.state.courseNameError;
          let formIsValid = true;
        
         if(typeof courseName["courseName"] !== "undefined") {
             if(!courseName["courseName"].match(/^[a-zA-Z]+$/)) {
                formIsValid = false;
                courseNameError["courseName"] = "Only letters";
             }        
         }
      
          this.setState({courseNameError: courseNameError});
          return formIsValid;
       }
	
        onSubmit(event) {
           if(this.canBeSubmitted()) {
	       event.preventDefault();
	    } else {
	       alert.show("Please enter course name")
	    }
        }

        onChange(courseField, event) {         		
           let courseName = this.state.courseName;
           courseName[courseField] = event.target.value;        
           this.setState({courseName});
       }

       render() {
	  const isEnabled = this.canBeSubmitted();
          return (
            <div>           
                <form onSubmit= {this.onSubmit.bind(this)}>
	              <input type="text" 
   		             placeholder="Enter Course Name"
                         onChange={this.onChange.bind(this, "name")} 
		             value={this.state.courseName["courseName"]}/>
                <span style={{color: "red"}}>{this.state.courseNameError["courseNameError"]}</span>
		<ButtonComponent disabled={!isEnabled}>name="Add"</ButtonComponent>
                </form>
            </div>
         )
       }
}

export default CoursePage;

