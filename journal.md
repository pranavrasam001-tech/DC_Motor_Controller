# date:20/12
# time spent:1.12hr
## description:
First I made sure the 24V power comes into the board safely. The power goes in through a screw terminal and then into a 15A fuse so if something shorts the fuse blows first and saves the rest of the board. Then I added a MOSFET that blocks the power if I connect the wires the wrong way round and it does this without getting hot. I also added a part that stops sudden voltage spikes and some big and small capacitors to keep the power smooth. At the end I put test points so I can check the voltage later with a meter.
## Images
<img width="398" height="265" alt="image" src="https://github.com/user-attachments/assets/e9653265-27f5-4f9c-9fb6-3442b2fd1040" />
<img width="553" height="225" alt="image" src="https://github.com/user-attachments/assets/b465b63f-ca8f-4bbc-a732-58dee57726b2" />
<img width="940" height="398" alt="image" src="https://github.com/user-attachments/assets/58f6370d-6556-41f4-83f2-95d919ebc9f1" />


------

# date:20/12
# time spent:1.47hr
## description:
Next I needed smaller voltages for the other parts of the board. I made a chain where the first regulator brings 24V down to 12V and the second one brings 12V down to 5V and the last one gives a clean 3.3V for the microcontroller. Doing it step by step keeps every regulator cool. Each one has its own capacitors and the 12V and 5V ones can tell the microcontroller when their power is good. I also put a small LED on every voltage so I can see straight away that all the power is on.
## Images
<img width="933" height="516" alt="image" src="https://github.com/user-attachments/assets/a7a19447-3cb5-4e44-90aa-f310fc878042" />
<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/6a85f507-a277-45a1-aa93-31b34d4bafa3" />
<img width="940" height="419" alt="image" src="https://github.com/user-attachments/assets/4fdad082-7a84-4f11-9b79-4ccd164e4c72" />
<img width="940" height="483" alt="image" src="https://github.com/user-attachments/assets/d5da9df9-f9a0-4755-9663-85820ce06c14" />
<img width="940" height="164" alt="image" src="https://github.com/user-attachments/assets/7d95fce3-4aad-40a9-951b-f320c5986580" />
<img width="885" height="384" alt="image" src="https://github.com/user-attachments/assets/7cc683e6-6cc2-43b5-a008-7233386ca17b" />
<img width="853" height="566" alt="image" src="https://github.com/user-attachments/assets/17f745bc-153f-45bb-9a68-05ff15ef3cb2" />


------

# date:20/12
# time spent:1.38hr
## description:
This part is the brain of the whole board. I used an STM32 chip because it is made for controlling motors and can read voltages fast. I followed the guide from the company that makes it and put small capacitors near every power pin and a crystal so it keeps the right time. I added a reset button and a jumper so I can load new code when I need to. There is a programming connector and plugs to connect a display and a computer. I planned every pin carefully so no two jobs share the same pin.
## Images
<img width="435" height="1019" alt="image" src="https://github.com/user-attachments/assets/3365e7af-7926-40cb-81fb-b4a2e9d8c80d" />
<img width="671" height="321" alt="image" src="https://github.com/user-attachments/assets/4a9c2532-22ca-4a0c-b999-f46f131bad41" />
<img width="940" height="314" alt="image" src="https://github.com/user-attachments/assets/342fd161-3c22-49eb-a3ea-48bc943bde4a" />
<img width="390" height="566" alt="image" src="https://github.com/user-attachments/assets/0e6b6f66-41c4-467d-944a-e255b12599c6" />
<img width="940" height="911" alt="image" src="https://github.com/user-attachments/assets/e89de4d1-3983-415d-a2ac-adc0aa121862" />



------

# date:20/12
# time spent:1.26hr
## description:
Here I worked on how the motor gets its commands. The microcontroller makes four on and off signals for the motor switches. Before they reach the driver they go through some small logic chips that stop two switches on the same side from turning on together even if the code has a mistake. I added a switch for forward and reverse and a run switch and a knob to set the speed. There is also a plug for outside controls and an emergency stop. Every input is set to off when the board first turns on so nothing moves by surprise.
## Images


------

# date:20/12
# time spent:1.41hr
## description:
Then I picked a driver chip that can turn all four motor switches on and off from one chip. It runs on 12V and turns itself off if that power gets too low. I added small diodes and capacitors so the top switches get enough voltage to turn on fully. A small resistor adds a tiny gap of time between switching so two switches never fight each other. Each switch has its own resistor and a pull down to keep it off. I also made a small circuit that shuts the driver off if the power goes too low or too high.
## Images
<img width="840" height="269" alt="image" src="https://github.com/user-attachments/assets/be724806-f7d1-45eb-a102-7a48bac415b7" />
<img width="419" height="789" alt="image" src="https://github.com/user-attachments/assets/007e19ab-6736-454e-ad0b-ab6e1583af32" />
<img width="375" height="558" alt="image" src="https://github.com/user-attachments/assets/a926a460-b278-46e4-9949-509fa02a76c1" />
<img width="940" height="797" alt="image" src="https://github.com/user-attachments/assets/ea544b2c-c6db-4b9d-bc2c-8204109f336b" />
<img width="940" height="268" alt="image" src="https://github.com/user-attachments/assets/e02cb811-d2fa-4b6c-a4c9-1c4961e33600" />
<img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/94bf30a2-2a8f-4542-80d5-f8eb83d0bc6b" />


------

# date:20/12
# time spent:1.29hr
## description:
This is where the big motor current flows. I used four strong MOSFETs that can easily handle the 15A I need and stay cool while working. Two are at the top and two are at the bottom and the motor sits in the middle so I can spin it forward or backward or stop it fast. I put big capacitors close to the switches to keep the power steady and a very small resistor to measure how much current the motor uses. I also left space for small parts that reduce noise and added a heat sensor and a heatsink to stop things getting too hot.
## Images
<img width="746" height="566" alt="image" src="https://github.com/user-attachments/assets/d653cbcf-83ef-47a6-a964-f6e700ecea18" />
<img width="256" height="353" alt="image" src="https://github.com/user-attachments/assets/75083cbe-f5b0-4a73-b71f-74957a58ccc0" />
<img width="438" height="571" alt="image" src="https://github.com/user-attachments/assets/900581f4-461a-466b-8726-1ce2e5c49d5a" />
<img width="321" height="339" alt="image" src="https://github.com/user-attachments/assets/a492e745-dd83-41c9-bee3-abc5867961c5" />
<img width="940" height="611" alt="image" src="https://github.com/user-attachments/assets/837f1448-0506-4659-9c29-189adec25d68" />

------

# date:20/12
# time spent:1.53hr
## description:
The last part was about watching the motor and keeping the board safe. I added a plug for an encoder so the board knows how fast and which way the motor turns. A small amplifier makes the current reading big enough for the microcontroller to read. If the current gets too high or the board gets too hot a circuit cuts the power to the motor straight away without waiting for the code. I also added a plug for a small screen and one for a computer and LEDs for power and run and fault and a buzzer for warnings. At the end I checked the whole drawing and it showed zero errors.
## Images
<img width="940" height="353" alt="image" src="https://github.com/user-attachments/assets/b182daaf-6599-412f-a287-0ae8dae696a6" />
<img width="556" height="334" alt="image" src="https://github.com/user-attachments/assets/94a8b992-8684-4ed3-b031-da1116dafb6e" />
<img width="809" height="271" alt="image" src="https://github.com/user-attachments/assets/a24a2721-2b59-48c8-86af-69ec8c8cfb26" />
<img width="940" height="591" alt="image" src="https://github.com/user-attachments/assets/403d62cb-a94a-426b-856c-22ed7632ffab" />
<img width="935" height="976" alt="image" src="https://github.com/user-attachments/assets/69f53a29-634e-4e8b-b694-97ed990d013a" />
<img width="748" height="503" alt="image" src="https://github.com/user-attachments/assets/2c12c959-be83-4425-aaa8-db432b3c43fc" />
<img width="940" height="638" alt="image" src="https://github.com/user-attachments/assets/a1dd4b4b-8992-4c12-9b8f-27346add7230" />

------

# date:21/12
# time spent:0.5hr
## description:
After the schematic was done I moved everything to the PCB editor. All the parts came in as one big heap in a corner of the page. The resistors and capacitors sat in long straight rows and the big capacitors were stacked down one side. Thin blue lines called airwires showed which pins still had to be joined. It looked very messy but it was a good start because every part had its footprint and nothing was missing. Now I had to spread them out and put each part in the right place.
## Images
<img width="940" height="842" alt="image" src="https://github.com/user-attachments/assets/12e03805-18b1-4b33-8516-3cc2219a6c32" />


------

# date:21/12
# time spent:1.62hr
## description:
Next I drew the board outline and placed the parts by their job. The power input and fuse went to the top left and the motor switches went to the top middle with the motor plug on the right edge. The power chips sit on the left and the STM32 chip is in the middle with its small parts close by. All the plugs went along the edges so they are easy to reach. The first try was too crowded so I made the board bigger and left uneven gaps between the small parts. Now it looks more like a person placed them by hand.
## Images
<img width="940" height="587" alt="image" src="https://github.com/user-attachments/assets/0bca2222-1c83-4d08-a71f-2a310b8d13cd" />
<img width="940" height="696" alt="image" src="https://github.com/user-attachments/assets/a968f71a-ade3-40f8-ad75-91c2cd14a20c" />



------

# date:21/12
# time spent:1.94hr
## description:
Then came the routing where every airwire becomes a real copper track. The red tracks are on the top side and the blue ones are on the bottom side. The motor power paths got thick tracks because they carry a lot of current. The signal lines are thin and stay away from the power area so noise does not mix in. Where a track had to cross another one I used a small via to jump to the other side. Slowly all the airwires were gone and every pin was joined.
## Images
<img width="940" height="627" alt="image" src="https://github.com/user-attachments/assets/e4b19b5b-ddec-441f-b6b5-60909f52cd13" />


------

# date:21/12
# time spent:1.33hr
## description:
After routing I ran the design rule check to find mistakes. The first run showed 14 errors. Some tracks of the UART line were too close to the board edge so I moved them inside. Then there were 10 errors left about tiny holes under two power chips that were smaller than the board allows. I made those holes bigger so the board maker can drill them. I fixed one error at a time and ran the check again each time.
## Images
<img width="940" height="614" alt="image" src="https://github.com/user-attachments/assets/3bdde509-4b3b-431c-afb5-7da820d30cfe" />
<img width="940" height="541" alt="image" src="https://github.com/user-attachments/assets/3bef80bf-53d5-4db6-9d0a-a449f4b38474" />


------
 
# date:21/12
# time spent:1.19hr
## description:
At the end I filled both sides of the board with copper connected to ground. This big copper area helps the board stay cool and keeps the signals quiet. I ran the check one last time and it showed zero errors and zero unconnected items. A few small warnings came from two chip footprints so I put the standard footprints back and added the heat vias again. Now the whole board passes the check and it is ready for the next step.
## Images
<img width="940" height="667" alt="image" src="https://github.com/user-attachments/assets/ae4e8735-8824-4d1c-8499-2ab694455291" />
<img width="940" height="623" alt="image" src="https://github.com/user-attachments/assets/30b1f6df-37bd-4336-800a-ef1bfeefd595" />
<img width="940" height="788" alt="image" src="https://github.com/user-attachments/assets/6bd8d092-e180-4a79-9bcd-01aaa1eae1de" />
