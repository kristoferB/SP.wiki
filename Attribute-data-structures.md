# Condition:

All Conditions should have:

/*   
Labels are used for grouping conditions. These groups are used for filtering
what conditions to use. Soon we will define groups in a better way
then only by strings (maybe uuid and SPSpec).
Default value: "default"  
*/  
group: String

/*  
Defines the kind of condition. 
Combined condition is used if no pre or post conditions are present. 
It is a preguard and a postaction. If a pre/post conditon is created
the combinedcondition will be treated as precondtion (should be converted )  
*/  
kind: "preconditon" | "postcondition" | "resetcondition" | "combinedcondition"


# StateVariables

domain: [elements]  
range: {start: Int, end: Int, step: Int}  
boolean: Boolean