## Problem Statement: 
	To add, remove and edit a parameter in Evaluation Parameter by the User
	
## Jobs to be done :
 
   * create a container [EvaluationParameter.js] that used to manage the state and handle events
   * create a child components [Form.js] and [Table.js]
   * Form component to handle the parameters from the input field
   * Table component to set the parameters in the grid
   
## Possibilities :
Event : onSelectButton()
Possibilities:

1. Selected button is add.
    possibilities:
        1.1. parameter not provided
                Jobs to be done:
                    * show alert message " please provide a parameter "

        1.2. parameter is provided
             possibilities:
                1.2.1. Parameter contains alphanumeric values
                        Jobs to be done:
                            * Show alert message " parameter should not contain alphanumeric values "
                            * Clear the input field

                1.2.2. Parameter contains uppercase values
                    1.2.2.1. Parameter contains partial values in uppercase
                                Jobs to be done:
                                    * Convert the parameter value to camel-case
                                    * Set the converted parameter value in the parameter grid

                    1.2.2.2. Parameter contains all values in uppercase
                                - refer 1.2.2.1

                    1.2.2.3. Parameter contains all values in lowercase
                                - refer 1.2.2.1

                1.2.3. parameter grid contains data
                            Jobs to be done:
                                * Set the parameter after the last data in the parameter grid

                1.2.4. parameter grid is empty
                            Jobs to be done:
                                * Set the parameter in parameter grid

2. Selected button is remove.

        pre-requisite:
          * parameter grid should contain data

        possibilities:
        2.1. Only one parameter in the grid
                Jobs to be done:
                    * remove parameter from the grid
                    * show message " No parameter to display "

        2.2. More than one parameter in the grid
                Jobs to be done:
                    * remove the parameter from the grid
       

3. selected button is edit. 

    pre-requisite:
        * Parameter grid should contain data

    Possibilities:
    3.1. parameter is provided
        3.1.1 Parameter contains uppercase
            Jobs to be done:
                -refer 1.2.2
                * Old parameter is replaced with the given parameter

        3.1.2 Parameter contains alphanumeric value
                -refer 1.2.1

            Jobs to be done:
                * Old parameter is replaced with the given parameter

    3.2. Parameter is not provided
            Jobs to be done:
                * Do not disturb the existing parameter
			
## Implementation Plan:				

./EvaluationParameter.js	

	// import the required dependancies for this component
	import React, { Component } from 'react';
	import Table from './Table';
	import Form from './Form';
	import classes from 'EvaluationParameter.css';
    
	// create a class based component
	class EvaluationParameter extends Component {
		constructor() {
		super();

       // initialize the state 
       this.state = {
          parameter: '', //it receives the parameter
	  values: []  // array,that have existing parameters
       }

        handleAdd = (event) => {
	
		//will get the parameter from user
		
		//store the entered parameter to a variable 
		 let values = [ this.state.values];
		
		// Push the stored parameter to the table   
        }
  
  render() {
    return (
      <div>
        <Form handleFormSubmit={ this.handleAdd }/>
        <Table values={ this.state.values }/>
      </div>
    );
  }
}

export default EvaluationParameter;
	
	
./Form.js
// import the required dependencies for this component
import React, { Component } from 'react';

class Form extends React.Component {
// render the Form
  render() {
    return (
      <div>
        <form {this.props.handleAdd}>
          <input type="text" value={this.props.parameter} />
          <button type="submit" value="Add">Add</button>
        </form>
      </div>
    );
  }
}
export default Form;		
					
./Table.js
		
	//  import required dependencies  
	import React, { Component } from 'react';
    
	// create class based component
	class Table extends React.Component {
	
	// render the table
	render() {
    const parameters = this.props.parameters;
    return (
	//Evaluation parameter grid with headers
      <div>
        <table>
            <tr>
              <th>Parameters</th>
              <th>Action</th>
            </tr>
        </table>
      </div>
    );
  }
}
export default Table;
				
				
				