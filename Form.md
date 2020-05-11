# Heading
* Form Component
* @param - props
* props contain field, button
* sample props
    1. const field = [{
                      "name": "id",
                      "labelValue": "Employee Id",
                      "type": "number",
                      },
                      {
                      "name": "name",
                      "labelValue": "Employee Name",
                      "type": "text",
                      }
                     ]
    2. const button = [
                       {
                        "type": "button",
                        "value": "Delete"
                        }, 
                       {
                        "type": "button",
                        "value": "Cancel"
                        }, 
                        {
                        "type": "submit",
                        "value": "Submit"
                        }, 
                      ]
* sample usage < Form field={field} 
                      button={button}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:
[onloadForm]

![onloadForm](http://www.plantuml.com/plantuml/png/RLB1Rjim3BtxAnvyoQKxR40lnb8KIB9Xm30CABPJBufDnnfaoPEeBS6IVnybjQdhxM2P4ib7FlBT1rQUusWgPHZuuFm8JxOZNtrLOl36ZPEpOk3DNN4tU900R9pjzI5wnTfPyE1TF0oOl9j2TJwVA-kOuFLXOBWU2x06hRE1qMio7TRuysXXrKXDjj1cx78nQa_ckp9HdFMtG1vV9B2-4TTaL4k3CzAj-7QMnVawWazJIcCwShxhJcusUV5eB-dbbpAwonp-KzlJpwWzIHBxI1aWx4QbJODUcP1VHYsPjzbInmPltubroLSAGHreWJJZW32uAFHbKjWJQ9pubBkaKgBEfV2GeluDodNhEOwuvJ5D-nQ6cCc7-jfNYPoNf6DBr4d3TQADIphbkEJjhTVOKX3MBKTFMA-hlFid3JG8h9W4sGh3iiK0PJkGzyx3xNzGo-5L3Xfy9Cu2AQ7T3F_fDHGegRwGbzHF-joUP7UwHIzuL_3FII1ehXc4rOjcLc274j5xDnRybyO-sIdoiw9NCpsjRh1Auab_tQNJsSsWxA4WvhmbufpgBiz1MvH1_TR6GBPfMRuof6Tz938WrGu5IN8A-X9nguFqTuB2-p0fUmSoD99bmUPX2IcDbSgL4CiBlHSZZkOl)

![onChangeForm](http://www.plantuml.com/plantuml/png/TPDBRzim3CVl_XGSTcW3T8_BW65eWgBPEkImOS2sdd9XRJeMgeSdKNa0-V2Z93VEiYI7n16f7__yaxuBZ9wZqU3il4ExeWT5kgcgtu4yl9d1W_C6Fi4No-Jpdy_4g7G0PM5X-yWbVx_VLnLgFc0WdyCQTQG0rNGwHgRJAjyymdybXZPVK0sW7UvLEJfcrHtLpy0TfR1ga9Mpq3eFX7K7TQ4_xKJQsZqhktf9ApqzPYdNghafeYO7_0_qP7dkJE-iF4YbUmpKWD0zSVIso87MEtE6UJrPMfX7do10w_IzKLh34q6F8O7O3JMWFXHXDoWky6neO05BWzx5LGUzTtrucn15-Y_tCyMlSua96EBEDHNPfahs9uiVHrl4PDGyJ64y7oqTZO-znAZqaio_x7EFdbKTDVfXMgUuHGkU_aJbfMaLW7sacqBRT2H03ufJW4pFEn2YTRoqScquQLJeDUw0l9UWeH1G3CAmjBUrqtBq-kFzU_dChl9-VaT343eNTPD8udZXNDs-o-apEDUlKJQtQN3xhzTGf9HXqxOcAaalgauqmDLf_U7EDzmg4yq0UZMgEUQh87ArsoGvboeS5v3idEfQ-02QcCc74Nrc46HGwSCKZeRQOxfimI3NdQmgTx1IQngsNBm6qe4kQbhOl1M5_v-2KK9vTORggWNK-cYV0g0d2F8SP9No6aDLtSbFDFel)