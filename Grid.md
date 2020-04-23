### Problem Statement:
1. To create a grid which can be used as generic component .
 
### Jobs to be done:
1. create a functional component name it as Grid.
1. Get data object from props.
1. Get the keys from data.
1. Create a wrapper for grid and header.
1. Create header data based on keys length.
1. Create component rowsRender.copmonent. 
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

1. Create a wrapper for grid and header
       
        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header" style={flex: keys.length}>
            </div> 
          </div>
        );
        }
        export default Grid;
     In grid css class
     height of 60%, when it exceeds scroll will come. 

1. Create header data based on keys length.

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header">
              keys.map((key, index) => {
                return (
                  <div 
                    className="header-data"
                    style={ flex: keys.length }
                    key={key}>
                    {key.toUpperCase()}
                  </div>); })
            </div> 
          </div>
        );
        }
        export default Grid;
        css :
        header,header-data css class have display flex. 
        override the  flex property with keys length.
1. Create component rowsRender.copmonent 
 
         const RenderRow = (props) => {
           return props.keys.map((key, index)=> {
             return <div className="list-data" key={props.data[key]}> 
              {props.data[key]}</div>})
             }
         export default RenderRow; 
  
1. Create a list and listdata based on data length.
        
        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header">
              keys.map((key, index) => {
                return (
                  <div 
                    className="header-data"
                    style={ flex: keys.length }
                    key={key}>
                    {key.toUpperCase()}
                  </div>); })
            </div> 
            data.map((row, index) => {
              return (
                <div 
                  className="list" 
                  key={index}>
                  <RenderRow 
                    key={index}
                    data={row} 
                    keys={keys}/>
                </div>); 
            })
          </div>
        );
        }
        export default Grid; 
        css : 
        list,list-data css class have display flex. 
        override the  flex property with data length.
  

        