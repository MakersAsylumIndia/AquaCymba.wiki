# Day 6
As the final day of the asylum we were given two extra hours (from 10:00 AM to 8:00 PM) to finish up our projects. From Day 5, we have made extreme amounts of progress and this day is the final push. Yesterday night I planned out how to create the ESP Dashboard on blynk and prepare some code to upload on the microcontroller. My teammates will now focus on preparing the model.

## Finalizing Blynk Code and IOT Operations
As mentioned previously, yesterday night, I prepared a dashboard on blynk through which our motors would be controlled. However, the code for actually transmitting singles and moving the motor forward needs to be written properly. To do so, I needed help from my supervisor as well as the aid of AI (As I am not adept with coding) Finally the code was finalized and we prepared a basic setup for moving forward and backward as well as left and right.

Moving forward and backward was quite simple, we simply had to make both propeller motors rotate in the same direction; moving left and right would involve rotating the motors in opposite directions. For moving Right, the right motor would rotate clockwise and the left motor anticlockwise - and vice versa.

### Images of Working on the IOT
![IMG_5218](https://github.com/user-attachments/assets/0890213e-a279-44e8-9378-6450afeb1f6f)
![IMG_5219](https://github.com/user-attachments/assets/e7a72188-e573-44c4-972c-3afde4793182)
![IMG_5220](https://github.com/user-attachments/assets/9b6bcb78-d972-48c7-92da-bfe200c50cbd)

## Preparing a CAD Model of the Roller Belt support and 3D printing Hinges
One of my teammates volunteered to dedicating themselves to CAD modelling the Hinge which took him a while but he nailed it (in Day 4) but now he is also CAD modelling the side bars of the conveyor belt. For a faster process, laser cutting was implemented to cut out pieces of acrylic -- although acrylic is brittle, it's appropriate for this prototype model. The design files and some schematic diagrams are uploaded on the AquaCymba Repository alongside the code discussed previously.

### Images of Teammate working and CAD models and refinining them with a supervisor
![IMG_5222](https://github.com/user-attachments/assets/c4911069-f282-4733-9b9d-5a488f2428a7)
![IMG_5221](https://github.com/user-attachments/assets/07e01383-e982-4ee9-a991-bad09edf0b13)

## Testing the Conveyor Belt
Finally, after arduous hours of refining the CAD model (and taking multiple laser cuts) we finally got the right dimensions to loop the conveyor belt around two opposite axles (PVC pipes) with just the right amount of tension. Finally the 3D printed hinges contained extruding nozzles that just fit the nozzle of the motors, allowing us to connect the conveyor belt to the motors.

### Images of Propped Conveyor Belt
![IMG_5224](https://github.com/user-attachments/assets/b8571abb-1ed8-48d5-b68e-c9d187656480)
![IMG_5223](https://github.com/user-attachments/assets/0564dc8f-8b2f-4204-8d1b-07aff790db7f)

## Big Disaster
Just as we had the feeling that the project was near its conclusion, something big happened. While I was propping the side panels for the Conveyor Belt, the acrylic broke! This happened because the wires soldered to the motors kept coming off and when we did solder them, the connections were basically reversed for one of the motors. This meant that once I clicked the button on my phone the the conveyor belt motors were both rotating on opposite directions and thus deformed the acrylic. However, the acrylic hadn't cracked just yet, while we were trying to remove the motors for rewiring and adjustments - as the motor nozzles were tighly clamped the extrusions of the 3d printed hinges - the acrylic cracked. This just highlighted the weakness of acrylic that anyone should be aware of.

### Images of the broken components
![IMG_5225](https://github.com/user-attachments/assets/6edb10a0-fa52-402a-8392-7bfb39c1307f)
![IMG_5226](https://github.com/user-attachments/assets/2d04e718-84bd-48a0-a0f0-8e0b71372bc4)

### Images of Adjustments
![IMG_5230](https://github.com/user-attachments/assets/705fc6a3-3161-4fa4-8d22-e301b532b6f4)
![IMG_5231](https://github.com/user-attachments/assets/e0c64ebd-f9b2-408c-8092-0cb2d98f2055)


## Final Fix
At the end, we realized that another mistake was that the dimensions of the side panels were composed of correct heights in the vertical supports of the acrylic as well. Thus, after the disaster, our aforementioned teammate once again indulged themselves with making changes to the CAD model and laser cut yet more pieces (2x). After the laser cutting, we finally set up everything up like we were supposed to and finally finished the project. In the end, while we were testing we double checked all the wiring was proper and finally ran some tests. We did  run into trouble with the inner side of the conveyor belt slipping due the molten rubber of the belt (as we had to shorten the conveyor belt loop using power tools and soldering rod) which lacks friction. This was simply fixed with us sanding the portion fixing our problem. Finally we also checked the ability of the conveyor belt to pick objects and we found that this was also a problem. Thus, we simply applied some double sided tape on the conveyor belt with the tape protector in place the top face of the tape. This basically made hinges by which 'trash' can be carried. Next, we double checked the propeller motors which were working as usual. Thus we concluded that our prototype was ready.

### Images of Final Model
![IMG_5232 2](https://github.com/user-attachments/assets/64df16cf-f6a1-47ff-a002-dc497a6373c3)
![IMG_5233 2](https://github.com/user-attachments/assets/160e2ddf-a24e-450d-a73b-269a87dc7e75)


