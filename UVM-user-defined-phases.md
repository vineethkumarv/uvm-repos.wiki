UVM supports user defined phases that are customizable by the user.These can be inserted anywhere.  
Steps to create a custom phase :  
  
1.Define.  
We create a phase by extending it from appropriate base class `uvm_task_phase`,`uvm_topdown_phase`,` uvm_bottomup_phase`.  If your phase consumes time extend it from uvm_task_phase else go with the requirement.Implement `exec_task` or `exec_func` 
2.Insert into a schedule.    

3.Use. 