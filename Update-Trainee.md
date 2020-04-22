# PROBLEM STATEMENT
        1. To update a trainee
        2. To delete a trainee
# JOBS TO BE DONE
        * create a container with state object and constructor to edit and delete a trainee.
        * create onClick event methods for cancel, update, delete trainee button.
        * create a wrapper for popup.
# POSSIBILITIES
	
	1. Update a trainee by adding new datas
	2. Update a trainee with same datas
	3. Update null values(update and delete button must be disabled).
	4. Delete a person
	    A pop up is shown with two buttons
	    (A message-"Do you want to delete the employee" )
		4.1.yes
		4.2.no
	5. usage of special characters.
		
# IMPLEMENTATION
	
	1.Create a container to edit and delete a trainee.
		file name: edit.trainee.js
		
		state object: employee[] inside a constructor.
		1.1.Update a trainee by adding new datas/update with same datas.
			create a function "updateTrainee".
			employee id is not editable.
			set "name, batch, year" in const "employee".
			(use promise for axios calls).
			axios.put('/update/{id}',employee).
			
		1.2.Delete a trainee
			create a funtion "deleteTrainee".
			(use promise for axios calls).
			axios.delete('/delete/{id}').
			1.2.1. a wrapper for popup
				show "Do you want to delete the employee" message
				two buttons: yes and no.

		1.3.Update null values
		   create a function "onNullValidation".
		   check if the input boxes are not null
		   check if the user has given space and entered(use trim)
		   
	    1.4.Usage of special characters
			create a function "onRestrictSpecialCharacterValidation"ck
			check if user does not use any special caracter.
			restrict user by using regex.
		
		1.5. onClick methods
			1.5.1. update - update the employee with entered details.
			1.5.2. cancel - must clear the input text fields.
			1.5.3. delete - must delete after the pop up confirmation
		componentDidMount() {
			invoke the update and delete trainee functions
		}
# PSEUDO CODE
* class EditTrainee extends Component {
 *   contructor() {
*      this.state = {
*        employee: [],
*        showModal: false
*      }
*     this.onOpenModal = this.onOpenModal.bind(this);
*     this.onCloseModal = this.onCloseModal.bind(this);
*   }
*  
*   onOpenModal () {
*     this.setState({ showModal: true });
*   }
*   
*   onCloseModal = () => {
*     this.setState({ showModal: false });
*   }
* 	  
*   onCancel() {}
*     
*   onUpdateTrainee() {
*     const employee = {
*       name: this.state.name,
*       batch: this.state.bath,
*       year: this.state.year,
*     }
*     axios.put('update/{this.state.id}', employee)
*     .then(res => console.log(res.data));
*   }

*   onSelectYes = () => {
*     axios.delete('/delete/{this.state.id}')
*     .then(res => console.log(res.data));
*     this.onCloseModal();
*   }
*   onSelectNo = () => {
*     this.onCloseModal();
*   }
* 	  
*   onDeleteTrainee() {
*     this.onOpenModal();
*   }
* 	  
*   render() {
*     return (
*       <>
*         <Popup onClickNo={this.onSelectNo}
*           onclickYes={this.onSelectYes}
*           open={this.state.showModal} 
*         />
*         <button onClick={this.onUpdateTrainee}></button>
*         <button onClick={this.onDeleteTrainee}></button>
*       </>
*     );
*   }
* }
* 	
* const Popup = () => {
*     const {
*         error,
*         open,
*         onClose,
*         onClickYes,
*         onClickNo
*     } = this.props;
*     
*     return (
*         <div>
*             <Modal 
*                 isOpen={open}
*                 onRequestClose={onClose}
*                 className={classes.modal}
* 				>
*                 <p>DO YOU WANT TO DELETE THE EMPLOYEE</p>
*                 <button onClick={onClickNo}>NO</button>
*                 <button onclick={onClickYes}>YES</button>
*             </Modal>
*         </div>
*     );
* }
