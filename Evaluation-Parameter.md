# **Problem Statement**: To add, remove and edit a parameter

## Event: onSelectButton()

### Possibilities:

    1. Selected button is add.

        possibilities:

            1.1. parameter not provided
                    Jobs to be done:
                        * show alert message " please provide a parameter "

            1.2. parameter is provided
                 possibilities:
                    1.2.1. Parameter contains alphanumeric values
                            Jobs to be done:
                                * Show alert message " parameter should not contain alphanumeric values "
                                * Clear the input field

                    1.2.2. Parameter contains uppercase values
                        1.2.2.1. Parameter contains partial values in uppercase
                                    Jobs to be done:
                                        * Convert the parameter value to camel-case
                                        * Set the converted parameter value in the parameter grid

                        1.2.2.2. Parameter contains all values in uppercase
                                    - refer 1.2.2.1

                        1.2.2.3. Parameter contains all values in lowercase
                                    - refer 1.2.2.1

                    1.2.3. parameter grid contains data
                                Jobs to be done:
                                    * Set the parameter after the last data in the parameter grid

                    1.2.4. parameter grid is empty
                                Jobs to be done:
                                    * Set the parameter in parameter grid

    2. Selected button is remove.

            pre-requisite:
              * parameter grid should contain data

            possibilities:
            2.1. Only one parameter in the grid
                    Jobs to be done:
                        * remove parameter from the grid
                        * show message " No parameter to display "

            2.2. More than one parameter in the grid
                    Jobs to be done:
                        * remove the parameter from the grid
           

    3. selected button is edit. 

        pre-requisite:
            * Parameter grid should contain data

        Possibilities:
        3.1. parameter is provided
            3.1.1 Parameter contains uppercase
                Jobs to be done:
                    -refer 1.2.2
                    * Old parameter is replaced with the given parameter

            3.1.2 Parameter contains alphanumeric value
                    -refer 1.2.1

                Jobs to be done:
                    * Old parameter is replaced with the given parameter

        3.2. Parameter is not provided
                Jobs to be done:
                    * Do not disturb the existing parameter