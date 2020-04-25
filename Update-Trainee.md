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
*     setState showmodal to true
*   }
*   
*   onCloseModal = () => {
*     setStateshowmodal to false
*   }
* 	  
*   onCancel() {}
*     
*   onUpdateTrainee() {
*     const employee = {
*      set name, batch,year for updating
*     }
*     axios.put('update/{this.state.id}', employee) // axios call for update.
*     .then(res => console.log(res.data));
*   }

*   onSelectYes = () => {
*     axios.delete('/delete/{this.state.id}') //axios call for delete
*     .then(res => console.log(res.data));
*     this.onCloseModal();//close the popup after the axios call.
*   }
*   onSelectNo = () => {
*     this.onCloseModal(); // close the popup
*   }
* 	  
*   onDeleteTrainee() {
*     this.onOpenModal(); // open the popup
*   }
* 	  
*   render() {
*     return (
*       <>
*         <Popup onClickNo={this.onSelectNo}
*           onclickYes={this.onSelectYes}
*           open={this.state.showModal} 
*         />
*         <button onClick={this.onUpdateTrainee}>UPDATE</button>
*         <button onClick={this.onDeleteTrainee}>DELETE</button>
*       </>
*     );
*   }
* }
* 	
* const Popup = props => {
*     const {
*         error,
*         open,
*         onClose,
*         onClickYes,
*         onClickNo
*     } = props;
*     
*     return (
*         <div>
*             <Modal 
*                 isOpen={open}
*                 onRequestClose={onClose}
*                 className={classes.modal}
*		>
*                 <p>DO YOU WANT TO DELETE THE EMPLOYEE</p>
*                 <button onClick={onClickNo}>NO</button>
*                 <button onclick={onClickYes}>YES</button>
*             </Modal>
*         </div>
*     );
* }

class Form extends Component {
  constructor(props){
    super(props);
    this.state = {
      fields: {},
      errors: {}
    }
  onHandle validation() {
    let fields = this.state.fields;
    let errors = {};
    let formIsValid = true;

    if(!fields["name"]){
      formIsValid is set false;
      errors name = "Cannot be empty";
    }

    if(!fields["batch"]){
      formIsValid is set false;
      errors batch = "Cannot be empty";
    }
        
    if(!fields["year"]){
      formIsValid is set false;
      errors year = "Cannot be empty";
    }

    if(typeof fields["name"] !== "undefined") {
      if(!fields["name"].match(/^[a-zA-Z]+$/)) { //name character validation
        formIsValid is set false;
        errors name = "Only letters";
      }        
    }

    if(typeof fields["batch"] !== "undefined"){
      if(!fields["batch"].match(/^[0-9]+$/)) { //number validation
        formIsValid is set false;
        errors batch = "Only numbers";
      }        
    }

    if(typeof fields["year"] !== "undefined"){
      if(!fields["year"].match(/^[0-9]+$/)) { // number validation
        formIsValid is set false;
        errors year = "Only numbers";
      }        
    }

    this.setState({errors: errors});
    return formIsValid;
  }
  contactSubmit(e){
    e.preventDefault(); //to prevent refreshing the page
    this.onHandleValidation();     
  }

  onHandleChange(field, e){         
    let fields = this.state.fields;
    fields[field] = e.target.value;        
    this.setState({fields});
  }
  render(){
    return (
      <div>           
        <form name="contactform" 
          className="contactform" 
          onSubmit={this.onContactSubmit.bind(this)}
          id="clearForm"
          >
          <div className="col-md-6">
            <fieldset>
              <input name="name" 
                type="text" 
                size="30" 
                placeholder="Name"
                onChange={this.onHandleChange.bind(this, "name")} 
                value={this.state.fields["name"]}
                minLength={3} maxLength={50}/>
              <span style={{color: "red"}}>
                {this.state.errors["name"]}
              </span>
              <br/>
              <input name="batch" 
                type="text" 
                size="30" 
                placeholder="Batch" 
                onChange={this.onHandleChange.bind(this, "batch")} 
                value={this.state.fields["batch"]}/>
              <span style={{color: "red"}}>
                {this.state.errors["batch"]}
              </span>
              <br/>
              <input name="year" 
                type="text" 
                size="30" 
                placeholder="Year" 
                onChange={this.onHandleChange.bind(this, "year")} 
                value={this.state.fields["year"]}
                maxLength={4}/>
              <span style={{color: "red"}}>
                {this.state.errors["year"]}
              </span>
              <br/>
              <button onClick={this.onCancelCourse}>cancel</button>
              <EditTrainee onClick={this.onContactSubmit.bind(this)}/>
            </fieldset>
          </div>
        </form>
      </div>
    )
  }
}
