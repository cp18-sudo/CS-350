# CS-350 Emerging Systems Architectures and Technologies

This repo has my project work from CS 350 at Southern New Hampshire University. The course was all about writing interface software to control hardware components on a Raspberry Pi and thinking about how hardware choices affect the performance of an application. The two artifacts I picked for my portfolio are the Morse Code state machine from Milestone Three and the AHT20 thermostat prototype from Module Seven.

## Featured Artifacts

### Morse Code State Machine (Milestone Three)

A Python program that blinks out SOS or CHRIS on two LEDs using standard Morse code timing. One button swaps which message is active and the other cycles through states. The whole thing is built around a state machine where each state represents a single dot, dash, or gap in the pattern, and transitions are driven by a timer so the timing stays consistent whether the user is pressing buttons or not.

Files:

- `artifacts/morse-code-state-machine/Milestone3.py`
- `artifacts/morse-code-state-machine/Milestone-3-Diagram.pdf`

### AHT20 Thermostat Prototype (Module Seven)

A thermostat prototype that reads temperature from an AHT20 sensor over I2C, displays the current temp and setpoint on a 16x2 LCD, and uses buttons to adjust the setpoint up or down. An LED turns on when the system is in a heating state, and the program sends temperature data out over UART every few seconds in a format a server could pick up. There's also a state machine that toggles the LCD between Celsius and Fahrenheit on a button press.

Files:

- `artifacts/aht20-thermostat/Thermostat.py`
- `artifacts/aht20-thermostat/ThermostatServer-Simulator.py`
- `artifacts/aht20-thermostat/Thermostat-State-Machine.pdf`

## Reflection

### Summarize the project and what problem it was solving

Both projects were about learning how to write code that actually controls hardware instead of just living on a screen. The Morse code project was basically a lesson in timing and state management. You can't just drop a bunch of sleep calls in a loop when you need to respond to button presses at any moment, so the state machine approach made it possible to blink a pattern and still react to input without anything feeling laggy. The thermostat project was more practical and tied everything from the course together. It was solving the problem of a real embedded system: read a sensor, show data to a user, let the user change a setpoint, drive an output based on the data, and send readings out to something bigger over UART.

### What did you do particularly well?

I think I did a good job keeping the state machine logic clean on both projects. For the Morse code one, I pulled all the timing constants out to the top of the file so it was easy to tweak the dot length or gap length without hunting through the code. On the thermostat I split things into separate functions for reading the sensor, updating the LCD, and handling button input, which made it way easier to debug when something wasn't working. I also got pretty comfortable with `scp` for transferring files from my Mac to the Pi, which saved me a lot of time compared to pasting code into `nano` and fighting with indentation.

### Where could you improve?

The biggest thing is testing. Most of my testing was just running the code and watching the LEDs or the LCD, which works but it's slow and it's hard to catch edge cases. On a bigger project I'd want to write actual unit tests for the state transition logic so I could verify things without needing the hardware hooked up every time. I also could've been better about error handling, especially on the I2C reads for the thermostat. Right now if the sensor hiccups the program doesn't handle it gracefully, which isn't great for something that's supposed to run continuously.

### What tools and/or resources are you adding to your support network?

The Raspberry Pi GPIO documentation and the `gpiozero` library docs were really helpful and I'll keep coming back to those. The Adafruit guides for the AHT20 and the LCD also made it way easier to get started since they had wiring diagrams and sample code. `ssh` and `scp` are just part of my workflow now for anything remote. Using VS Code with the Remote SSH extension made editing files on the Pi feel basically the same as editing locally, which is a huge quality of life improvement.

### What skills from this project will be particularly transferable?

State machines are the big one. Once you start modeling problems as states and transitions you see them pretty much everywhere. I already used the same approach in one of my CS 499 enhancements for trend analysis and I'll keep reaching for it. Working with hardware also taught me to slow down and test assumptions early, like checking LED polarity and confirming row alignment on the breadboard before writing any code. That habit of verifying the small stuff before moving on carries over to debugging software too.

### How did you make this project maintainable, readable, and adaptable?

I kept each file broken up into small functions instead of one giant loop, named things clearly so you could read the code top to bottom and follow what's going on, and pulled timing values and pin numbers out as named constants at the top of each script. That way if I wanted to change a pin or speed something up I didn't have to dig through the logic to find it. I also added comments explaining why I did things a certain way, not just what the code does, so someone coming into the project later could pick up where I left off without having to reverse engineer the decisions.

## AI Usage

I used OpenAI Codex to help prepare the GitHub repository structure and text submission link. The project artifacts and reflection describe my own course work.
