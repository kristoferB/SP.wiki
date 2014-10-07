# Hierarchy:

Things and operations will have a list of children:

children: [ID, ID2, ..., IDn]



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
If no kind is defined,  it is used as a pre-guard and post action 
*/  
kind: "preconditon" | "postcondition" | "resetcondition" 


# Things

statevariable: {

domain: [elements]  
range: {start: Int, end: Int, step: Int}  
boolean: Boolean

}