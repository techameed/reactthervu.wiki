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