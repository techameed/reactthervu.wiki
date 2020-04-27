### PROBLEM STATEMENT
To show a Popup when delete button is clicked.

### JOBS TO BE DONE
1. show a popup when delete button is clicked.
2. popup must have no and yes buttons.

### IMPLEMENTATION
import React from 'react'
import classes from './popup.css'
import Modal from 'react-modal'
import Button from './ButtonComponent'

1. create a functional component and name it as Popup.
2. get open, onClose, onClickYes, onClickNo from props.
3. return Modal with 
      <Modal 
        isOpen={open}
        onRequestClose={onClose}
        className={classes.modal}
      > 
   a message "Do you want to delete";
        <Button type={button} 
          value={NO}
          color={green}
          onClick={onClickNo} 
        />
        <Button type={button} 
          value={YES}
          color={red}
          onClick={onClickYes} />
      </Modal>
### SEQUENCE DIAGRAM 
[popup sequence digram](file:///C:/Users/Dakshina/dakshina.ofs/temp/src/thervu/out/src/popup/popup.png)
