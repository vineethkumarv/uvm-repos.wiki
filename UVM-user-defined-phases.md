UVM supports user defined phases that are customizable by the user.These can be inserted anywhere.  
Steps to create a custom phase :  
  
1.Define.  
We create a phase by extending it from appropriate base class `uvm_task_phase`,`uvm_topdown_phase`,` uvm_bottomup_phase`.  If your phase consumes time extend it from uvm_task_phase else go with the requirement.Implement `exec_task` or `exec_func`.  
2.Insert into a schedule.    
We can insert the new user defined phase in between any of the existing phases. And to do so we need to create a handle for the uvm phase scheduler or domain.   

3.Use. 