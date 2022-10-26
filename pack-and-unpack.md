# UVM object pack and unpack  
 Pack and unpack are a part of UVM automation macros that are used to pack class variables to convert into bitstream. 
  
**Why pack and unpack?**

In bus protocol,you will be having a large amount of data on particular bus transaction and hence it becomes very tough to extract specific field value from that bus transactions. So we use classes on higher level,so that by using different fields,it becomes easy for you to control the value of those fields.  
But in real hardware,everything is in bits,so you need to convert those class fields into valid bit patterns and transmit them along the bus.for that we use pack at transmitter and unpack at receiver. 
