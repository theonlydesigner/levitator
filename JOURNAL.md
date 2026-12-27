## Entry 1: December 25
so after the message of @Hridhaan for cookie grant i was super ready to build a project, i spent around half an hour for the project idea and when i remembered an experiment in school about pushing object with the help of invisible sound waves i thought of creating a levitator. i researched a bit more to realise that if only use sound waves from bottom the object will just go above and fall down so i'll need two pcb on top and bottom for that(which is fine because we get 5 pcb). i'll use passive buzzers to blast 40khz sound waves from 6 on the bottom and 6 on top. this should levitate small and light objects. 
**total time spent: 1.0 hours**

## Entry 2: December 26
i researched more about the schematic and the components i'll need like resistors, capacitors, buzzers, polyfuse, control drivers etc. i was fairly new with some of the components so i spent another half an hour to research about them and used a but of ai mode to get personalized learning for me. i created the schematic with what i now knew and it turned out pretty good. but i realised tht if i use pinecil to solder i might not be able to assemble some of the components so i planned to use some bigger footprints and swapped out the symbol of the usb c connector i used to power only so its easier for me to solder on. thus i had a new schematic which worked perfectly in erc. i assigned the footprints and had to create a new footprint for the buzzer as well as remove the tht pads from xiao footprint. i almost forgot, i also had to change the mounting hole which i added in center coz i am not really going to place a screw there but am just doing that for the hole.
![images](images/schematic.png)
![images](images/assignFootprint.png)
![images](images/mountingHole.png)
![images](images/buzzer.png)
![images](images/xiao.png)
**total time spent: 4.0 hours**

## Entry 3: December 27
nothing much today. i completed all the routings and placements in the pcb. i had to use the calculator to get decimal perfect numbers so i dont mess up the pcb. i put the buzzers in a circle in b/w with all other components alternating between the front and back layer to manage routing. i also used 0.4,0.6 and 0.8mm traces to use for high voltage and data traces. i also came up with name and silkscreen ideas and some backstory(its crazy trust me). so the story is that the top pcb is an alien ship and bottom is earth and the alien ship is picking up stuff from earth. since aliens are related to area 51 and our buzzers use 40khz waves i named this area 40. seems great right?
<img width="617" height="602" alt="image" src="https://github.com/user-attachments/assets/02a50e4e-3657-448f-a7f7-e67738abfd3b" />
![images](images/frontPCB.png)
![images](images/bottomPCB.png)
**total time spent: 3.5 hours**
