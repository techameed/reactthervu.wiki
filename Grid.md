### Problem Statement:
1. To create a grid which can be used as generic component .
 
### Jobs to be done: 
1. create a functional component name it as Grid.
1. Get header, data object from props.
1. Get the keys from data.
1. Create a wrapper for grid and header.
1. Create header data based on keys length.
1. Create component rowsRender.copmonent. 
1. Create a list and listdata based on data length.
1. create a footer.

### Heading:
    Generic Grid component
    @param - props
    props contains header, data object 
    header : [
      {isCheckable: true, name: 'selectAll', onChangecheckbox:onChangecheckbox},
      {name:'employeeName' isSortable:true,
      {name:'employeeAge'},
      {name:'employeeGender', doRadiobutton:true , values:{valueOne: yes , valueTwo: no}
      {name:"action", edit=onEditEmployee , delete=onDelete }               
    ]
     
    data : [
      {
       'employeeName': 'Rocky', 
       'employeeAge': 21, 
      }
      {
       'employeeName': 'Nagu',
       'employeeAge': 22, 
      }
    ]
    footer: [
      {
        textContent: 'Remarks',
        includeInputBox : true,
        type : 'Text',
        placeholder : 'Enter Remarks',
        value : '',
        onChange : onChangeInputBox (function)  
      }    
      {
        textContent: '',
      }

    ] 

sample usage:
      <Grid header={header} data={data} footer={footer} />
       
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

1. Get header data object from props

        import React, { Component } from 'react';
        import classes from './Grid.css';
        
        const Grid = props => {
        
        const {header, data} = props;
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
                    
                return (
                  <div 
                    className="header-data " 
                    style={{ flex: keys.length }}
                    key={index}>
                    { header.isCheckable ?  <input type="checkbox" onChange=key.onChangecheckbox />}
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
           const {keys, data, header } = props;
           return keys.map((key, index)=> {
             return <div
                      className="list-data" 
                      style={{ flex: keys.length }}
                      key={index}> 
                     {header[index].isCheckable ? <input type="checkbox" onChange=key.onChangecheckbox /> : ''}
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
                     { header.isCheckable ?  <input type="checkbox" onChange=key.onChangecheckbox />}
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
                    header={header}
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

1. create a footer : 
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
                     { header.isCheckable ?  <input type="checkbox" onChange=key.onChangecheckbox />}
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
                    header={header}
                    key={index}
                    data={row} 
                    keys={keys}/>
                </div>); 
            })
            footer.map((row, index) => {
              return (
                <div 
                  className="list-no-flex" 
                  key={index}>
                  <RenderRow
                    footer={footer} 
                    key={index}
                    data={row} 
                    keys={keys}/>
                </div>); 
            })
          </div>
        );
        }
        export default Grid; 
  Css part : 
   Footer contains no flex. 
### Sequence Diagram : 
![](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuGf8B4hDAr7GjLDmByfCKR1IS2vAJIn9LKW7yO9I2qjJYqkuG5909K1-NafgKL1-UJ5GeNjgNceHI2c83rUAK08t4rDfSK5-Nd4gt5Y86r3jHgXo09e8T2a0z)