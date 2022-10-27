# UVM object pack and unpack  
 Pack and unpack are a part of UVM automation macros that are used to pack class variables to convert into bitstream.   
|Method | Description |    
|------|-------|  
| pack |Performs a bit-wise concatenation of object's properties into an array of type bit.|   
| pack_bytes | Performs a bit-wise concatenation of object's properties into an array of type byte. |  
| pack_ints | Performs a bit-wise concatenation of the object's properties into an array of type int. |   
|do_pack | The do_pack method is the user-definable hook called by the pack methods.|
|unpack | Extracts property values from an array of type bit and stores into correct class variable. |  
| unpack_bytes | Extracts property values from an array of type byte and stores into correct class variable. |  
|unpack_ints | Extracts property values from an array of type int and stores into correct class variable.|    
|do_unpack |The do_unpack method is the user-definable hook called by the pack methods.|
 
**Why pack and unpack?**

In bus protocol,you will be having a large amount of data on particular bus transaction and hence it becomes very tough to extract specific field value from that bus transactions. So we use classes on higher level,so that by using different fields,it becomes easy for you to control the value of those fields.  
But in real hardware,everything is in bits,so you need to convert those class fields into valid bit patterns and transmit them along the bus.for that we use pack at transmitter and unpack at receiver. 
