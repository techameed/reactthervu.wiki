## Problem Statement: 
To add the evaluator with  subcourse by the admin.

## Jobs to be done:
1.  Create a container Evaluator.js which uses to manage state and handle events. 
1.  Create a child component in which a text box is to be dislayed by default to enter evaluator name ,the component 
    handle parameters from the input field .
1.  Create another child component in which Course table with checkbox should be created for selecting course and 
    dropdown for selecting subcourse.
1.  Add button has to be created for adding evaluator with course/subcourse which has to be displayed like a grid with 
    edit and delete icons.

## Possibilities:
1.   No parameters are provided in the input box by default.(user has to enter the evaluator name).
1.   Parameter contains alphanumeric values anad uppercase values.
1.   If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please 
     enter the evaluator name or please enter course'.
1.   Only after the user enters the another evaluator the grid row will add another row.


## Implementation:
     ./Evaluator.js
     import required dependencies from the component
          //import React, { Component } from 'react';    
          //import Grid from '../controls/Grid/Grid.js';
          //import Input from '../controls/Input/Input.js';
          //import classes from 'Evaluator.css';
     
       //Create a class based component
            class Evaluator extends Component {
                constructor() { 
	       	    super();
     //Initialize the state which receives the evaluator 
               this.state = {
                evaluator:'',
     //disable button if entered values is true 
                disableAdd: true 
     //create a array that has existing evaluator names
            existingEvaluator: []; 
     //If error occurs it stores in 
                     errors: {}
      //Validation.
      // the value property of input element and updating the state in onChange method 
     can easily test this regex in onChange and update the state only when the input will be valid.
         
            this.state={EvaluatorName:''}
            this.handleChangeEvaluatorName = this.handleChangeEvaluatorName.bind(this);
          }
	    handleChangeEvaluatorName(event){
                if(event.target.value.match([a-ZA-z ])!=null) {
                    this.setState({EvaluatorName: event.target.value});
                }
         //EvaluatorName is invalid
          }else{
         //"EvaluatorName doesn't match"
          }


      // render(){
           return(
           <div className="pattern-validation">
              <label className="col-sm-0 control-label" htmlFor="textinput"> Name : &nbsp; </label>
              <input type="evaluator name" value={this.state.EvaluatorName} 
		  onChange={this.handleChangeEvaluatorName}  
		  placeholder="EvaluatorName" className="form-control">
	    </input>
          </div>
          )
         }
        } //

      //Create a div element for table to select course with checkbox with const course.
          <div>
             <table>
                   ...
             </table>
          <div>
       Create render() to render the table to DOM.

   Event: 

       // A textbox will call this eventHandler
                 onChange = (event) => {
       //the text s changed using setstate
                this.setState({ parameter: event.target .value })
               }
                   resetEvaluator() {
                   this.setState ({
                    paraameter :''
                  });
               }   
        
       //  A click on add button will call eventHandler
                 onAddHandler = (event) => {
       // validate evaluator, disable the add button
                this.setState({ disabled: false});
       // will get the evaluator and store in variable
	      let evaluatorName = [this.state.existingEvaluator];
       }

     componentDidMount() {
           //Start a Get request to URL
           //use axios to get data from backend
           //update state with data

        render() {
            return (
               <div>
                 <Form onSubmit={ this.onAdd }
		  <Input
		     inputType={"text"}
		     value={this.state.evaluator}
		     placeholder={"Enter EvaluatorName...."}
		     onChange={this.onChange} />
		   // import button component from control folder
                       // Get props and disable the add button 
		     <Button disable={!this.state.evaluator} >Add</Button> 
                </div>
         );
        } export default Evaluator } />
               

       ..//controls/Grid.js   (Generic)

    Create a Grid.js as common grid component in controls 
    folder which can be used across screens.
        import React, { Component } from 'react';
	import classes from './Grid.css';
            const getHeaderName = (header) => {
             
               return header.name
            }
         let flexLength = 3 / props.headers.length;
          return (<div className = "grid-header">
               {
             props.headers.map(header => {
               flexlength = header.flexLength ? header.flexLength : flexLength;
                  return (
                      <div
                          key = {index}
                           style = {{ flex : flexLength,
                                     textAlign : "center" }}>
                          <input
                               className = "heading"
                               type = 'heading-bold'
                               content={header[headings]}
                               isAction = 'false'
                           />
                      </div>
                    );
                 }
                  return(
                        <div className={'header-item' ${header.headerClassname}'}
                           key = {index}
                           style = {{"flex": flexLength}}>
                           {getHeaderName(header)}
                        </div>
                  );
                }) 
                   const getRowName = (Rows) => {
             
                   return rows.name
            }
         let flexLength = 3 / props.rows.length;
          return (<div className = "grid-rows">
               {
             props.rows.map(rows => {
               flexlength = rows.flexLength ? rows.flexLength : flexLength;
                  return (
                      <div
                          key = {row-index}
                           style = {{ flex : flexLength,
                                      textAlign : "center" }}>
                          <input  
                               className = "rows-index"
                               type = 'rows'
                               content={row[rows]}
                               
                           />
                      </div>
                    );
                 }
                  return(
                        <div className={'rows-item' ${rows.rowsClassname}'}
                           key = {rows-index}
                           style = {{"flex": flexLength}}>
                           {getRowName(rows)}
                        </div>
                  );
                }) 
                


        //sample 
                    const headers = [
                    {
                       name: 'Header 1',
                       isAction: false,
                       mappingColumn: 'header1'
                    },
                    {
                       name: 'Header 2',
                       isAction: false,
                       mappingColumn: 'header2'
                     },
                     {
                       name: 'Header 3',
                       isAction: false,
                       mappingColumn: 'header3'
                    },
                    {
                       isAction: true,
                       actionConfigList: [
                    {
                        name: 'Edit',
                        callback: onEdit
                    }
                    ]
                   }
                 ];
                        const rows = [
                      {
                        EvaluatorName: "Prabha",
                        course: "java",
                        Action: "Edit delete"
                      },
                      {
                        EvaluatorName: "Kiran",
                        course: "js",
                        Action: "Edit delete"
                      },
                      {
                        EvaluatorName: "karthik",
                        course: "oops",
                        Action: "Edit delete"
                      }
                   ];
                    * sample usage:
                        <GridComponent headers={headers} rows={rows}></GridComponent>
                    */
                
            
















	class Grid extends React.Component { 
	  renderHeadingRow = (cell, cellIndex) => {
         const {headings} = this.props;

         return (
         <Cell
            key={`heading-{cellIndex}`}
            content={headings[cellIndex]}
            header={true}
          />
         )
       };
  
     renderRow = (row, rowIndex) => {
        const {rows} = this.props;

       return (
          <tr key={`row-${rowIndex}`}>
              {rows[rowIndex].map((cell, cellIndex) => {
                return (
                  <Cell
                    key={`{rowIndex}-{cellIndex}`}
                    content={rows[rowIndex][cellIndex]}
                 />
                )
            })}
           </tr>
        )
    };

    render() {
        const {headings, rows} = this.props;

        this.renderHeadingRow = this.renderHeadingRow.bind(this);
        this.renderRow = this.renderRow.bind(this);
    
        const tableHead = (
           <tr key="heading">
              {headings.map(this.renderHeadingRow)}
           </tr>
        );

        const tableBody = rows.map(this.renderRow);
  
        return (
           <table className="Table">
               <thead>{tableHead}</thead>
               <tbody>{tableBody}</tbody>
           </table>
          );
         }
       }
     
     ./Cell.js
      import React, { Component } from 'react';
	export default function Cell ({
             content,
             header,
          })
             const cellData = header (
                <th className = "Cell Cell-header">
                       {content}
                 </th>
             ) : (
          <td className="Cell">
                {content}
           </td>
         );

          return (cellData);
          }
                   
	//Grid.css
	
	.Grid {
       border-spacing: 9px;
       background-color: 'Pale-blue';
       box-shadow: 15px;
    }

     .Cell {
        border: 1px solid Black;
        padding: 4px;
        text-align: center;
    }
	






















   	
          
 

























