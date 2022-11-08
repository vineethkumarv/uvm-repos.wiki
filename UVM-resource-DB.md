**uvm_resource_db** is a type-parameterized class that serves the same purpose as congfig_db but **does not follow the hierarchical order**.It is not instantiated and the methods in it are accessed using scope resolution operator.  
Ex: `uvm_resource_db#(int)::set(scope,name,val);  




There are several common functions of the uvm_resource_db class that allow you to add or retrieve data. The following table highlights the most common functions used.  

|**Sr. No.**|**Method**|**Description**|
|------------|----------|----------------|
|1.|get_by_type| Get a resource by type.  |
|2.|get_by_name|Imports a resource by name.|
|3.|set|Create a new resource, write a val to it, and set it into the database using name and scope as the lookup parameters.|
|4.|set_default|add a new item into the resources database.|
|5.|set_anonymous|Create a new resource, write a val to it, and set it into the database.|  
|6.|read_by_type|Read a value by type.|
|7.|read_by_name|locate a resource by name and scope and read its value.|
|8.|write_by_name|write a val into the resources database.|
|9.|write_by_type|write a val into the resources database.|
|10.|dump|Dump all the resources in the resource pool.|  