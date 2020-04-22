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
    Generic Grid component
    @param - props
    props contains data object 
    const data=[
        {id: '10601', name: 'Rocky', batch: 'B1', year: 2019},
        {id: '10602', name: 'Annamalai', batch: 'B1', year: 2019},
        {id: '10603', name: 'Basha', batch: 'B1', year: 2019},
        {id: '10604', name: 'Thirumalai', batch: 'B1', year: 2019},
        {id: '10605', name: 'Thookudurai', batch: 'B1', year: 2019},
        {id: '10606', name: 'joseph', batch: 'B1', year: 2019},
      }    
    ]
    sample usage:
      <Grid data={data} />
       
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

1. Get data object from props

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        return(
        
        );
        }
        export default Grid;

1. Get the keys from data

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        const keys = Object.keys(data[0]);;
        return(
        
        );
        }
        export default Grid;

1. Create a wrapper for grid

       import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        const keys = Object.keys(data[0]);;
        return(
        
        );
        }
        export default Grid;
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

        