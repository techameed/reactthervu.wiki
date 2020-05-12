# Heading
* Form Component
* @param - props
* props contain field, button
* sample props
    1. const field = {
  name: {
    config: {
      labelValue: "User Name",
      placeholder: "Enter User Name",
      type: "text",
      id: "name"
    },
    validation: {
      config: {
        required: true,
        isCustomValidationNeeded: true,
        isEmail: false,
        onlyLetter: true,
        min: 5,
        max: 12
      },
      message: {
        required: "User Name should not be empty",
        min: "User Name must contain minimum of 5 character",
        max: "User Name should be within 12 character"
      }
    }
  }
 2. const value = {id: "10677", name: "Sai Ramya", year:"2019", batch: "B1" }
 3. const customValidation = this.onCheckPasswordWithAtleastOneNumber()
      * customValidation is invoked only when isCustomValidationNeeded property in validation is true
 4. const validatedFormValues = this.updateState()
 5. sample usage < Form field={field} 
                     value={value}
                     validatedFormValues={validatedFormValues}
                     customValidatation={customValidatation}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:
[onloadForm]
![onloadForm](http://www.plantuml.com/plantuml/png/RLB1RjGm4BtdAvxsifTo0AcNYAqgjGLnGKWLd7fnayd6o1u7UqAxelllZEqiIwCUuemzRzwyiTzr4XDbzWw1NJ3zfn1zqnWdG0uHYNkApJUZWTm4FmNM0E-kQhh5lG9m4tYm-paQiO4XOmppViGKmvIQbvUNXeCGejsFWZ1WHTQY2vm4WoNNOuS_3mmsdjeIeIlSTUFC8xaVnisQt7nF5F5LWPiBJKtET3G6fserTyUYoTS8EKovJEXPojxskkESnGCVyyblusnVPdYZTwHViusaHH9dAWJfpXlhMWp6fN8Is1qSYQY64mZUAjjb3hrvRl7-WqQbcwUKp9xMxEUvaCOmknwFX2ShesKjHZUQQ3hjK6QWAc1JXE0-uy51SWdvIGu5L1HiLenwcD_Y4bLlsYmAJyW5MjZekIFgjVic3uHZNdKvbhVTxN1BISVjP8w4tQufpbWSqYA94L9crbdh6oSOxa4nXeZm-9CwIQzgqE8pIR5FXVPd_jDfgbJQVMK-xP_TUtjWuss7GVbEvDK-QFzL4BPdHsqXOK4CCVZAVnRsXQTPJdxV_kUsxGMssLhvR_ky1huP3UyhOwbxat4PzQxSW-NbefwiS_36ikYtNDBYb3mCo7HZPTAQohvclBL9zHrWy35DXgz0ZZon51UjALLOxTpeOEL1hpMOlViB)

![onChangeForm](http://www.plantuml.com/plantuml/png/TPDBRzim3CVl_XGSTcW3T8_BW65eWgBPEkImOS2sdd9XRJeMgeSdKNa0-V2Z93VEiYI7n16f7__yaxuBZ9wZqU3il4ExeWT5kgcgtu4yl9d1W_C6Fi4No-Jpdy_4g7G0PM5X-yWbVx_VLnLgFc0WdyCQTQG0rNGwHgRJAjyymdybXZPVK0sW7UvLEJfcrHtLpy0TfR1ga9Mpq3eFX7K7TQ4_xKJQsZqhktf9ApqzPYdNghafeYO7_0_qP7dkJE-iF4YbUmpKWD0zSVIso87MEtE6UJrPMfX7do10w_IzKLh34q6F8O7O3JMWFXHXDoWky6neO05BWzx5LGUzTtrucn15-Y_tCyMlSua96EBEDHNPfahs9uiVHrl4PDGyJ64y7oqTZO-znAZqaio_x7EFdbKTDVfXMgUuHGkU_aJbfMaLW7sacqBRT2H03ufJW4pFEn2YTRoqScquQLJeDUw0l9UWeH1G3CAmjBUrqtBq-kFzU_dChl9-VaT343eNTPD8udZXNDs-o-apEDUlKJQtQN3xhzTGf9HXqxOcAaalgauqmDLf_U7EDzmg4yq0UZMgEUQh87ArsoGvboeS5v3idEfQ-02QcCc74Nrc46HGwSCKZeRQOxfimI3NdQmgTx1IQngsNBm6qe4kQbhOl1M5_v-2KK9vTORggWNK-cYV0g0d2F8SP9No6aDLtSbFDFel)