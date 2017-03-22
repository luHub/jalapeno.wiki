# Welcome to the jalapeno wiki!

# This wiki page contains examples of pepper usage:

#Read me: 
The following document contains examples of simple tasks that Pepper Robot could achieve with the intention to ease developers learning curve so they can focus on the Ontology related solution, prototype and test it.

### Note: Always is better to read documentation check [http://doc.aldebaran.com/2-4/getting_started/helloworld_choregraphe_dialog.html#helloworld-choregraphe-dialog]


#Dialog Block:
                         +----------------+ Outputs should be configured
                         |                  on the ".top" file associated
                         v                  with the block.
+---------------------+                     $out1=1 will acti^ate a signal from out1
|                     +-----+
|                     |out1 |
|                     +-----+
|                     +-----+
|                     | out2| <------------+ $out2=0 will stop a signal coming from out2
|                     +-----+
|      ^              |
|      |              |
|      |              |
+---------------------+
       |
       |
       |
       |
       |
       +------------------------------+ To associate a dialog to a "Dialog Box"
                                        Click on the box, under "edit
                                        box" and select the Topic.




`````
topic: ~Hello()
language: enu
#Example 2: More Complex Rules
u:(do stuff) sending output 1 $out1=1
u:(do other stuff) sending output 2 $out2=1
u:(do nothing) stapp $out2=0 
`````




