## Problem Statement:

	To add, remove and edit a parameter in Evaluation Parameter

## Events : 
    
  ### **Event 1** : **onload**
 
   ## Jobs to be done :

   * create a container [EvaluationParameter.js] that used to manage the **state**and **handle events**
   * create a child components [Input.js] and [Grid.js]
   * Input component receives **props** from container 
   * The values from **props** are set in Input Tag
   * Grid component receives **props** from container 
   * The values are set in the grid component

 ## Sequence Diagram
![Evaluation parameter](http://www.plantuml.com/plantuml/png/ZP1DIyD048Rl-HNlhIrKlUSWnG_KGq7erSkOJ3UBczqmEwlqtxi9jHgCZNCOM7ZUZvrDL19DhIl8AMwThTvm_qukaThWdqcePMN1bdqga6TdQxuJ-c31nVNFLudWT-ouqfvTBhvTSB9Ph2Oy7ctK88TiqANOd1KUqQoQAbcY2Zwgf2f30qzEfy1VN9ufxkySOL96r7xlWw0bJyPw0-kxfCiJkbhZDQa6tqVkhKaoMBruSDlf0KPiZOQfPhcgIMcChS4YGROS8ncEbmNoiA_F_aqomBFVUkfxbeWPFcP26md9DEWaT75E_v2BZ-H3_R47vankXjFyfuKFoX1h6aNO7tKel-w18gzYarTgtIS0)

 ### **Event 2** : **onChange**

  ## Jobs to be done :

   * Enter a parameter
   * Add a entered parameter by clicking a *Add* button 
   * Display the added parameter in *Grid*

  ## Sequence Diagram:
[![onloadEvaluationParameter](https://user-images.githubusercontent.com/63391496/83149497-c9316a00-a117-11ea-8f66-9db0ca2112c8.png)](onChange EvaluationParameter)

## Possibilities:
Event : OnAdd()

Possibilities:

1. Selected button is add.

    possibilities:

        1.1. parameter not provided

        1.2. parameter is provided
             possibilities:
                1.2.1. Parameter contains alphanumeric values

                1.2.2. Parameter contains uppercase values
                    1.2.2.1. Parameter contains partial values in uppercase

                    1.2.2.2. Parameter contains all values in uppercase

                    1.2.2.3. Parameter contains all values in lowercase

                1.2.3. parameter grid contains data

                1.2.4. parameter grid is empty
				
Event : OnRemove()

Possibilities:

	1. Selected button is remove.
		possibilities:
			1.1. Only one parameter in the grid

			1.2. More than one parameter in the grid

Event : OnEdit() 

Possibilities:
	1. selected button is edit.

		Possibilities:
		1.1. parameter is provided
			1.1.1 Parameter contains uppercase/lowercase
			
			1.1.2 Parameter contains alphanumeric value

		1.2. Parameter is not provided
