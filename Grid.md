### Problem Statement:
1. To create a grid which can be used as generic component.
 
### Jobs to be done:
1. create a functional component name it as Grid.
1. Get data object from props.
1. Get the keys from data.
1. Create a wrapper for grid.
1. Create a wrapper for header.
1. Create header data based on keys length.
1. Create a list and listdata based on data length.

### Heading:

                const headers = [
                {
                   id : 1,
                   name: 'Header 1',
                   mappingColumn: 'header1'
                },
                {
                   id : 2,
                   name: 'Header 2',
                   mappingColumn: 'header2'
                 },
                 {
                   id : 3, 
                   name: 'Header 3',
                   mappingColumn: 'header3'
                },
               
             ];
                    const rows = [
                  {
                    id : 1,
                    header1: "Prabha",
                    header2: "java",
                    header3: "Edit delete"
                  },
                  {
                    id : 2,
                    header1: "Kiran",
                    header2: "js",
                    header3: "Edit delete"
                  },
                  {
                    id : 3,
                    header1: "karthik",
                    header2: "oops",
                    header3: "Edit delete"
                  }
               ];
                * sample usage:
                    <GridComponent headers={headers} rows={rows}></GridComponent>
                */
            
        
### Implementation:

     - create a file Grid.component.js in control folder
     - create a file grid.css in control folder

1. create a functional component name it as Grid

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        return(
        
        );
        }
        export default Grid;

1. Get the header ad listData object from props

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {header, listData} = props;
        return(
        
        );
        }
        export default Grid;

1. create a div for grid-content


       import React, { Component } from 'react';
       import classes from './Grid.css';

       const Grid = props => {
        
         const {header, listData} = props;
         return(
          <div className={classes['grid-content']>
          </div>
        );
        }
     In grid-content css class
     give a css style display as grid.
     height of 60%, when it exceeds scroll will come. 

1. create a header and header data  

       import React, { Component } from 'react'
       import classes from './Grid.css';

       const Grid = props => {
         const {headers, listData} = props;
         const headerFlexLength = headers.length;
          return(

           <div className={classes['grid-content']>
           <div className={classes['header']} style={{ flex: headerFlexLength }}>

           { headers.map(header => {
               return (
                   <div
                        key = {header.id}
                        className = "heading-data"
                    >
                      {header.name}
                    </div>
          }
          </div>
          </div>
        );
        }
       export default Grid;
       
       css part 
       give a css display flex for header class
       give a css flex length as headerFlexLength variable for header class. 

1. create a div for listData.

       import React, { Component } from 'react';
       import classes from './Grid.css';

       const Grid = props => {
        
         const {headers, listData} = props;
         const headerFlexLength = headers.length;
         const listFlexLength = listData.length;
         return(

           <div className={classes['grid-content']>
           <div className={classes['heading']} style={{ flex: headerFlexLength }}>
           { headers.map(header => {
               return (
                   <div
                        key = {headers.id}
                        className = "heading-data"
                    >
                      {name}
                    </div>
          }
          </div>
          <div className={classes['list-data-wrapper']} style={{ flex: listFlexLength }}>
          { listdata.map(listData => {
               return (
                   <div
                        key = {list.id}
                        className = "list-data"
                    >
                    {header1}
                    </div>
          }
          </div>
          </div>
        );
        }
       export default Grid;
       css part: 
       give a flex for list-data-wrapper.
       give a flex length as listFlexLength for list-data

        