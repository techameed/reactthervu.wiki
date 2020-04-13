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
**FileName** : TextBox.js          
**Folder** : Control

import React from 'react';

const TextBox = () => {

     return(
      <div>
      <form>
      <input type="text" placeholder="course name"/> 
      </form>
      </div>
    ); 
}

export default TextBox;

**FileName** : AddButton.js          
**Folder** : Control

import React from 'react';

const AddButton = () => {

      return 
      <div>
      <button>Add</button>
      </div>
}

export default AddButton;

import React from 'react';

const CourseTable = () => {

      return
       <div>
       <div className="heading">
       <div>Course </div>
       <div>Actions</div>
       <div>
       <div className="row">
       <div> Eg.Java </div>
       <div> Edit and delete icon </div>
       </div>
}





