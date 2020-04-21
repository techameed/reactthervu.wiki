### * Problem Statement:
1. To create a grid which can be used as generic component.
 
### * Jobs to be done:
1. Create a functional component.
1. Create a flexlength for managing the length of grid headers and rows.
1. Set the inputs of grid rows and headers in the array[].
1. Add the icons in the grid to perform actions.

### * Heading:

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
            
        
### * Implementation:
                   ..//controls/Grid.js   (Generic)

                Create a Grid.js as common grid component in controls folder which can be used across screens.

        import React, { Component } from 'react';
        import classes from './Grid.css';
        const getHeaderName = (header) => {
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
                      
                           className = "heading"
                           type = 'heading-bold'
                           content={header[headings]}
                           isAction = 'false'
                       
                  </div>
                );
             }
            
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
            




 