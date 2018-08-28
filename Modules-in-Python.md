Modules are used to separate functions or executable statements from main program and store it in separate file with extension *.py

This is useful when the same module function is used by different program.  This scenario is called as  "Write Once, Store Once, Call Any time & Any where". There are also built-in modules that come as part of python interpreter.  Some modules can be installed separately as they come as packages and imported. 

Modules can be called in the main program using import keyword as shown below:

	• import module_name  
		→  Imports the module into main program
			§ For Example: import math will import the math modules in the main program so that all the functions inside math modules can be accessed.
		→ Function can be called like module_name.function_name([parameters])
			§ Example: a = math.cos(45)
		
	• from module_name import <<func1>>,<<func2>>,…
		→ Used to import specific functions from the module_name to be used in main program.
			§ Example: from math import sin,cos,tan will import sin, cos and tan functions from the math module. Only these 3 function can be used in the main program.
		→ Functions imported can be called directly as normal function.
			§ Example: a = cos(45)
	• from module_name import *
		→ Used to import all the functions inside the module so that main program can use it.
			§ Example: from math import *
		→ Any Function in the module math can be called directly. 
