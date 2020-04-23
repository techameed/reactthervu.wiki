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
    props contains header, data object 
    const header = [
      {isCheckable: true, name: "selectAll", checkBox:<input type="checkBox" />},
      {name:"employeeName" isSortable={true} sortOrder="ascending"},
      {name:"employeeAge"},
      {name:"action"}               
    ]
    
    const data = [
      {
       'checkBox': <input type="checkBox" />,
       'employeeName': 'Rocky', 
       'employeeAge': 21, 
       'action': <input type="text" value=" />},
      {
       'checkBox': <input type="checkBox" />,
       'employeeName': 'Nagu',
       'employeeAge': 22, 
       'action': <button type="button"  onClick={this.OnDelete}>Delete</button>},
    ]
sample usage:
      <Grid header={header} data={data} />
       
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
        
        const {header, data} = props;
        const keys = Object.keys(data[0]);;
        return(
        
        );
        }
        export default Grid;

1. Create a wrapper for grid and header
       
        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {header, data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header">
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
        
        const {header, data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header">
              header.map((key, index) => {
                // Sorting logic will come in future
                    if (header.isSortable) {
	                  return ((header.sortConfiguration.order =='desc') ? <a classname = "cursor-pointer" onClick=() 
                              => {
		             onSort('desc',header);
			})>{header.name}</a>
			   <a className="cursor-pointer" onClick={() => {
			      onSort('desc',header);
                        })>(header)</a>);
                    } else {
                         return header;
                    };

                return (
                  <div 
                    className="header-data " 
                    style={{ flex: keys.length }}
                    key={index}>
                    { header.isCheckable ?  header.checkBox : ''  }
                    { header.name ? header.name.split(/(?=[A-Z])/).join(' ').toUpperCase() : ''}
                  </div>)
                })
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
           const {keys, data } = props;
           return keys.map((key, index)=> {
             return <div
                      className="list-data" 
                      style={{ flex: keys.length }}
                      key={index}> 
                     {data[key]} 
                    </div>
           })
         }
         export default RenderRow; 
  
1. Create a list and listdata based on data length.
        
        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {header, data} = props;
        const keys = Object.keys(data[0]);;
        return(
          <div className="grid">
            <div className="header">
               header.map((key, index) => {
                // Sorting logic will come in future

                return (
                  <div 
                    className="header-data " 
                    style={{ flex: keys.length }}
                    key={index}>
                    { header.isCheckable ?  header.checkBox : ''  }
                    { header.name ? header.name.split(/(?=[A-Z])/).join(' ').toUpperCase() : ''}
                  </div>)
                })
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
  

        