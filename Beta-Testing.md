**This software is designed for users who have at least some theatre background, there may be some terminologies that who has no theatre background don’t know, that’s why we have a glossary for those terminologies. Please consult the glossary for those terminologies marked with “*” if you don’t understand them.**
 

# Connecting to a light

   1. **Use case:** As a lighting technician, I will first connect the light to an power outlet, and change the light’s profile so it accepts DMX data, and also set the start address of the light(A lighting technician must be able to do this).  I will connect one end of USB cable to the computer USB port and the other end of cable to the Enttec Open USB to DMX* converter (the blue box). Then I will connect a DMX* cable to the Enttec Open USB to DMX* then connect the other end of the cable to the fixture*. I will then run the LCS.exe file which will then bring up a window with three text boxes.  I will click on the top box and type in what the name of the fixture* is.  I will click on the middle box and type in an integer that reflects the DMX* start address programmed into the light, this address must be the same as the start address you set in the light.  I will click on the bottom box and enter the number of necessary channels needed to control the fixture* outlined in the connected fixture’s DMX* profile.  I will then hit enter bring me to the main control page.

   2. **Test Procedure:**
      1. Target
         1. The target is to test the connection between the fixture* and software using Enttec Open USB to DMX* converter, usb cable, and DMX* cable.
      1. Testing Procedure
         1. Begin by downloading and installing the ENTTEC Open DMX* USB drivers (driver is a software component that lets your computer and a device communicate with each other) by following the following steps
            1. Download driver through this link: http://www.ftdichip.com/Drivers/CDM/CDM21218_Setup.zip
            2. Open the folder in which the file is located
            3. Select the file named “CDM21218_Setup.zip” and right click on it
            4. From the list that appears, select “Extract All”
            5. In the Window that appears, make sure that “Show extracted files when complete” is checked (you can check or uncheck it by clicking on the box to the left of the text).  After doing so, click the button labeled “Extract”
            6. After another windows appears that shows a file named “CDM21218_Setup.exe,” double click on the file named “CDM21218_Setup.exe.” (double click on a file by left clicking on a file twice with rapid succession)
            7. A window requesting administrative approval will appear.  If there is a box labeled “Password,” have the person who set the computer up for you to enter their password by clicking on the box labeled “Password” and type in the password and click on the button labeled“Yes.”  Otherwise, click the box labeled “Yes”.
            8. A new window should appear labeled “FTDI CDM Drivers.”  Click on the button at the bottom right of the window labeled “Extract”
            9. A new window should appear named “Device Driver Installation Wizard”  click on the button at the bottom right of the window labeled “Next”
            10. Click on the circle labeled “I accept this agreement” and then click on the button at the bottom right of the window labeled “Next >”
            11. Click on button on the bottom right of the window labeled “Finish”
         1. To download our software, perform the following steps:
            1. On our homepage at http://www.acsu.buffalo.edu/~ryang5/, click on the button called “Instruction” at the top of the webpage.
            2. Under the section labeled “Software Needed:,” click on the link labeled “LCS Software”
         1. Connect the ENTTEC Open DMX* USB (Blue Box) to the computer via USB, and make sure a lighting fixture* set in DMX* mode is connected to the blue box via a DMX* connection.
         2. Open the Software by double clicking on the file called “LCS.exe”
         3. A window may appear saying “Windows Protected your PC.”  If this is the case, click on “Get info,” and then click the button in the bottom right of the window labeled “Run anyway.”  If this window does not appear, skip this step.
         4. Name your light fixture* by clicking on the box labeled “fixture* name:” and typing the name.  Enter the starting DMX* address for your lighting fixture* by clicking on the box labeled “Start address:” and typing the starting DMX* address into the box.  Enter the number of DMX* addresses your light fixture’s profile needs by clicking on the box labeled “Number of channels:” and typing the number of channels your fixture’s profile needs into the box.
         5. Click on the button labeled “Enter”
         6. Set the desired look for the current scene*, by holding the left mouse button down while the cursor is on top of the desired slider in the section of the window labeled “Current Scene*,” and moving the mouse up or down, until the slider is in the desired position.  Repeat as necessary with the other sliders in the “Current Scene*” section to create the desired look(In order to display different light colors, you must first set intensity channel of the fixture* to some level, the channel varies on different lights, thus you have to read the light manual to know which exact channel is intensity).
         7. Observe that the light creating the desired look
      1. Expected Outcome
         1. There should be no red text in the upper right hand corner of the main control page(above the green GO button), if there are red texts *No DMX lights connected*, it means the light is not connected properly with the software. Moving sliders in the Current Scene* section should change what the fixture* is doing correctly based on the DMX* profile.


# Live control 

   1. **Use case:** As a lighting designer I will move the sliders located in the box labeled “Current Scene*”.  I will move these with in accordance with the connected fixture’s DMX* profile in its user manual in order to get the light into the desired state and look.


# Scene* swap 

   1. **Use case:** As a person who is interested in controlling DMX* based lighting fixtures, I will be able to change from one look, to another very easily, by fist, setting the desired currently used scene* by using the sliders in the section labeled “Current Scene*” to set the fixture’s DMX* address values to the desired look.  Following this, use the sliders in the section labeled “Next Scene*” to set the fixture’s DMX* address values to create the desired look for the scene* following the current scene*.  Lastly, simply click on the button labeled “Switch Scene*” to switch between the two previously set scenes.

   2. **Test Procedure**
      1. Test Goal
         1. The test goal is to test the ability to swap set looks via the “Switch Scene*” button
      1. Test Procedure
         1. Begin by downloading and installing the ENTTEC Open DMX* USB drivers by following the following steps
            1. Follow this link: http://www.ftdichip.com/Drivers/CDM/CDM21218_Setup.zip
            2. Open the folder in which the file is located
            3. Select the file named “CDM21218_Setup.zip” and right click on it
            4. From the list that appears, select “Extract All”
            5. In the Window that appears, make sure that “Show extracted files when complete” is checked (you can check or uncheck it by clicking on the box to the left of the text).  After doing so, click the button labeled “Extract”
            6. After another windows appears that shows a file named “CDM21218_Setup.exe,” double click on the file named “CDM21218_Setup.exe.” (double click on a file by left clicking on a file twice with rapid succession)
            7. A window requesting administrative approval will appear.  If there is a box labeled “Password,” have the person who set the computer up for you to enter their password by clicking on the box labeled “Password” and type in the password and click on the button labeled“Yes.”  Otherwise, click the box labeled “Yes”.
            8. A new window should appear labeled “FTDI CDM Drivers.”  Click on the button at the bottom right of the window labeled “Extract”
            9. A new window should appear named “Device Driver Installation Wizard”  click on the button at the bottom right of the window labeled “Next”
            10. Click on the circle labeled “I accept this agreement” and then click on the button at the bottom right of the window labeled “Next >”
            11. Click on button on the bottom right of the window labeled “Finish”
         1. To download our software, perform the following steps:
            1. On our homepage at http://www.acsu.buffalo.edu/~ryang5/, click on the button called “Instruction” at the top of the webpage.
            2. Under the section labeled “Software Needed:,” click on the link labeled “LCS Software”
         1. Connect the ENTTEC Open DMX* USB (Blue Box) to the computer via USB, and make sure a lighting fixture* set in DMX* mode is connected to the blue box via a DMX* connection.
         2. Open the Software by double clicking on the file called “LCS.exe”
         3. A window may appear saying “Windows Protected your PC.”  If this is the case, click on “Get info,” and then click the button in the bottom right of the window labeled “Run anyway.”  If this window does not appear, skip this step.
         4. Name your light fixture* by clicking on the box labeled “fixture* name:” and typing the name.  Enter the starting DMX* address for your lighting fixture* by clicking on the box labeled “Start address:” and typing the starting DMX* address into the box.  Enter the number of DMX* addresses your light fixture’s profile needs by clicking on the box labeled “Number of channels:” and typing the number of channels your fixture’s profile needs into the box.
         5. Click on the button labeled “Enter”
         6. Set the desired look for the current scene*, by holding the left mouse button down while the cursor is on top of the desired slider in the section of the window labeled “Current Scene*,” and moving the mouse up or down, until the slider is in the desired position.  Repeat as necessary with the other sliders in the “Current Scene*” section to create the desired look.
         7. Follow Step 7’s instructions, but within the section labeled “Next Scene*” to create the desired look for the next scene*.  Make sure the two scenes will create a visibly different look.
         8. Click on the button labeled “Switch Scene*” to swap the “Current Scene’s” and the “Next Scene’s” sliders.
         9. Observe the difference in the lighting fixture’s output to verify that the light’s look did change.
      1. Expected Outcome
         1. The fixture’s look should have swapped from the look outlined in the “Current Scene*” section to the look outlined in the “Next Scene*” section.


# Timed transitions

   1. **Use case:** As a Lighting Designer I will move the sliders in the “Current Scene*” and “Next Scene*” section in accordance with the connected fixture’s DMX* profile outlined in it’s user manual.  Once two desired looks are achieved I will then type in an integer into the text box below the green button in the top right corner that denotes duration in milliseconds for the transition.  I will then hit the big green go button to initiate the transition.




** The definition for this term can be found in the glossary if need be*