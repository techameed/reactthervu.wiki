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
[popup sequence diagram](http://www.plantuml.com/plantuml/png/ZT71JiCm30RW-vx23r1u0AIX2SIH3S5fnv1weoAnG-o0fghlZjjCLIMqYLD-EzEtsDs8kgmb1aYSIbf1FU7c_Xpkm6TqYk3WKCXhn-G2U8w92Kd1KGla8a9dMU3bad941Kv83J0z1XQieVEVUvGvRnaEcIEap4cMp3EtBXZJoSwGTJzIGyFqYby5HIVHkkJ7C3G-E96jYzQR8ifj78NXijbhBcZtjRryUZqx0VdW7reA3qMLoNwYfsH_zJwLG_FjGh5okxE7SE2yxeyPqIxEKwxxUTpX_zp-wMtsChP_DLlao5LbCS09fNucXafQcR5ESsKV1nVasa9QDfTO9sYrGMfB3By0)


