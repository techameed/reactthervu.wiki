## Problem Statement:
	
	To view and edit the course with respective subcourse.

## Jobs to be Done:
	
	            * Create a ManageSubcourse.js as a class based component to manage state and handle events.
	        
                * Import Dropdown component & Button component from control folder. 
	        
                * In Dropdown component,filter contains the list of course which is given in CoursePage.
	
                * The filter is used to choose a course.
	
                * After the selection of course,On clicking the configure button,it navigate to configure Evaluation 
                  sheet.
	
                * Import Grid component from control folder.
        
                * The Grid contain fields such as Course, Subcourse and Action.
        
                * The course field contains the courses, selected from the dropdown filter.
         
                * The Subcourse field contains the subcourses for particular courses which is configured from configure 
                  Evaluation sheet.
        
                * The Action field contains edit link and status of the configure Evaluation sheet 
        
                * On clicking the link,it navigate to configure Evaluation sheet for editing course, subcourse and 
                  configurations in evaluation sheet. 
   
	
## Possibilities:

	 Event: OnFilter()
		
		possibilities:
			1.selected a course in filter
				1.1 course list is provided
				
				1.2 course list is not provided 
				
	 Event: OnClick()
		
		possibilities:
		    1.selected a configure button
				
                           1.1 Navigate to configure Evaluation sheet
			   
	 Event: OnEdit() 
	
		possibilities:
			1.selected  a edit link
			
				1.1 Navigate to configure Evaluation sheet
            
                        2. selected a edit link with status as In progress
				
				2.1 Navigate to configure Evaluation sheet with partially filled data submitted as draft.






	## Sequence Diagram:

![onload Manage Subcourse](http://www.plantuml.com/plantuml/png/XP11Ry8m38Nl_HKM5q1Yuzx3X3QaxSA9AnVJc3PQcaIECyQ_NxoXQQsWyo5Iw-yzss-J15boxofq0Y_EDk-mGuyjxVEn2PaJmOvyhg3KtXhQCfw9uU7fxrSDmU_9KIFABkO_3l1hCL_UqB_P984lHHnpwXRpzHtLbLF9QBCQck2JS6uAyCsYap4qPhJ6p6rl9XI29FgU0aElXFKj60xHXBDVX2Ysk2zN1m_KHxb0ozP0HsY8rmO5TVh9jfbHoODVmJ6B13_ylm9Y3hoZbB2bz5X1AVBcxarScZHvZiCZkJeL3ZxGPGBG7J-nZuvWDevw1bDUs-kzDQZVTNMGZaDkEuYbcwRahoMJeLIJ6UedvpzhPFzErsQbeMtAatlt1G00)

![onchange Manage Subcourse](http://www.plantuml.com/plantuml/png/fLLDRnit4BtxLppuiWwWDa2FB5p4aT8qHLC45TfBamErEzebp2KN_B1ZoFhlvP1hLb8LjsWENfESDuzl7idHAn-a2t7Ki4PRsRsvaphAeApv89qSAP2xk90wOAbLUultqiYUrd7JskWyuJsPU040QzNHoibxSlZcXyEPICHhqjG6nburXG6Ledbn9lydvODr3n2OeX-kcfVdioekfPme4sYjyS75DW4obeiubN-A0N2AES_jI0Q23_pTMeUH4ShqM3axTVRUNDc9JVGl5jZ44ApXlRQgZowR-z60nYaye7Ugmq2o8_Uoaq4UmxxDgiXqNwp0fI0zAvuLhP8Y0P-mCp_2u6pi1qmfwckwiO7WL3y4s6tDX41n2gKeN6E7Z-QoxE4l1Vv4cWENFyixURd8mzNhI_x_YJ_xv_IzJGuSQSi-70l4UOKvjwgRRKIImvlkeFnoeFPMRZG9RANsXFqY2TsDSfgKwPTMnv6hgrSzIzz8hzeIMsP10ZjU1n0U9XBtgfkHW2RJXq5yjm3AWjIgDwBHj0tDFYtn7okfNivAzeivy9libAtoycfcKlwcPRC5WejKjZD99GHAe2mTbI8QcKDDZfLnAU4NvKFsXGykymW0pPjEXGoEddZyhZtSi9LQRsHxoq-OeocL1UugGxCYJO6U6CeiSvHwMCNimQTzlWdvQ5b8ANDPRb1YuflJB2hwkGlpcj_J_xZE9GzpPtYQNbSnfQZcfkiQdYd_mQbHkWUnOqFst_EYDRaF_XXDEPpTTXwnQcHCqSxQyk3wEYNz8NMavI1DJscXwllTaplJNy2rSSV4FDywEzREye_ivTmng1PeJSigqRHFeMRkGWiZxrGl0o5O6FeSCCcUAkKfrI7xtxyCwu4eGE3N0www4wZYu1bOoR_8TDQ1jrJBbwQ3pw5gnirdPQDVIgt_hRL0O4q1OQ2PpX_pUJXgITrH1sLoEywCZu-FzVZovLUc_sz7zswBoC5o19HIePMvPVRoSD7cnxf8WNkbDGwFvBn7NsKYiNZgi3nd9fEm8uuGfqw6ueAdi0vfKdzzNgLF7FLV)