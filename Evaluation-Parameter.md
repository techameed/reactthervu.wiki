## Problem Statement:

	To add, remove and edit a parameter in Evaluation Parameter

## Events : 
    
  **Event 1** : onload
 
   ## Jobs to be done :

   * create a container [EvaluationParameter.js] that used to manage the **state**and **handle events**
   * create a child components [Input.js] and [Grid.js]
   * Input component receives **props** from container 
   * The values from **props** are set in Input Tag
   * Grid component receives **props** from container 
   * The values are set in the grid component

 ## Sequence Diagram
![Evaluation parameter](http://www.plantuml.com/plantuml/png/ZP1DIyD048Rl-HNlhIrKlUSWnG_KGq7erSkOJ3UBczqmEwlqtxi9jHgCZNCOM7ZUZvrDL19DhIl8AMwThTvm_qukaThWdqcePMN1bdqga6TdQxuJ-c31nVNFLudWT-ouqfvTBhvTSB9Ph2Oy7ctK88TiqANOd1KUqQoQAbcY2Zwgf2f30qzEfy1VN9ufxkySOL96r7xlWw0bJyPw0-kxfCiJkbhZDQa6tqVkhKaoMBruSDlf0KPiZOQfPhcgIMcChS4YGROS8ncEbmNoiA_F_aqomBFVUkfxbeWPFcP26md9DEWaT75E_v2BZ-H3_R47vankXjFyfuKFoX1h6aNO7tKel-w18gzYarTgtIS0)

 **Event 2** : onChange

  ## Jobs to be done :

   * Enter a parameter
   * Add a entered parameter by clicking a *Add* button 
   * Display the added parameter in *Grid*

  ## Sequence Diagram:
![EvaluationParameter onChange](http://www.plantuml.com/plantuml/png/dLPFRnkt4xtxKmpoEwmDAF4FFHNRs8WjEQc11Z2YD9Sc1sevsYNC9RVaqBOWwxkNGqfKX4gswmKaQsVUl7apmp_-u4au2hq6QxGLykfEw218MNCZdEYHq1qT2KqmrggvXJrk-8mc745yfahYn8dxQ7jx_lDR7ScdgB4XnXvNMnOeDDN97exVbIVh5f5W2BuxhauFHnPi3DkZieR66aykD16Ky5pK7k0kBZ_xS8VpE1I4u8c_vzP1BunebMb1cI7GSO6UZ60MYApXb7FL1fUelXl0Vg05j4v9w518TATIaDY5lKlYqCWdYt4HWC_MSSt2Ql0Hl4u2r3aRsWu6PmTVueqb1AVQZi3ESnYiEvkhWpFuAnO0Iu3lXXO3rb0HFb0rOYjdPyjquGbxk39tobdJerdx1oqQxAoEaYFgoh0y0SD6QWPPC-w4QIFFF9Y6Qu5idePPhsXhPklgkT8_EILtAi-jtYaV3jJFiL33kluyAQWt3L1-t65pAsQQfGhj4LQZA7NPYs5GfXrR7NeJyKLFAcycl6goRvm4rR1aUtnIF--LN2C1D9gMklgN4K0s2ArQKrSQvrIjeea_h6GIovZOUmDh9QlHsl55I6MBFBRcPCfVf1xMG2vWJcUYoaYG7TcqKqfTYUJAOyg_Smb_A4-fBqlMoJmrG1omL7dmmIF_lcv-JjW8hMUYkUN3Wxqnb0Kk2qCrGOs46uRyTfWZ-s7TbH-h7wmo3PkbvSBBA0uiqXJDn0cz0__QyO8Xk76sGUzPLKuKFtDh8wYaORLfxrpQXyr4k3X6FxTUBzE9yT_tQeuhctNzUbOavPvM5r9M_ARyZLEzS8jwoRrS_PQtMBe4FgxtLxtSx3Ik4n8cwsTjJnvBOziFrg2XYPAVRJ04hpXgf-ZkL8CrIFi9gPWFCvKG9hnuK3OMQGaRGbb3YrGYTttFfEUszyhZo_Bkyxw8WcDlCgm6wj0KSBOU9f-6XbSal8KmI448K-BlUqKTJ0I9GeGwidZR8zmg8tdLp8NImU6BKttC-9Zg2_uTq5DYGBbpLvsTWJNVOZJcWpmQIe8__S5nGmrnpDlRu3LBXjS_7yhSG8Xk9PC_NTCecWwQh6Ys06NkR6n3ku5X8V7RApnLuKzUjcbZSlZQvVyCWjyOMoH0mxV4gLIU_uv0ue16SdBM-QteVBSxAeSKdF7fj2kUJ7km_d-dtS_9XzAhI2VA5zR7nyVDnBVDzl7rTQCRbz5jhGn4dmvcDGT5VBwHK37BXHxYC4EFJZKRMFJVAwr1AZzeiO0tyBwnsZhutw-N_u_FULMOdoIgtf-ckFCthro5r_FIaTmt3px-zdE5CghS6IsKtVCXVeLU_mC0)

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
