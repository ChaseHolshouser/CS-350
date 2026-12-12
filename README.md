# CS-350
Python-based smart thermostat built on a Raspberry Pi using an embedded state machine, GPIO interrupts, PWM, I2C temperature sensing, LCD output, and UART communication, with a proposed architecture for future cloud integration.


## Project Reflection

### Summarize the project and what problem it was solving.

The goal of this project was to develop a working smart thermostat prototype for a fictional company called SysTec. The thermostat needed to monitor temperature, allow users to adjust the temperature setpoint, and switch between heating, cooling, and off modes. I also had to establish serial communication and research hardware architectures that would allow the thermostat to eventually communicate with cloud-based software over Wi-Fi.

### What did you do particularly well?

I think I did particularly well integrating the different hardware components and getting them to work together through Python. I encountered several issues with the breadboard and wiring throughout this course, but I was able to troubleshoot those problems and get the thermostat functioning as intended. I was also pleased with how the state machine turned out and how it simplified the logic behind the different operating modes.

### Where could you improve?

One area where I could improve is my familiarity with embedded hardware and circuit design. I spent more time than I anticipated troubleshooting wiring issues throughout the course. Developing a better understanding of hardware components and creating more organized wiring layouts would help me complete similar projects more efficiently. I would also like to expand the project by implementing actual cloud connectivity.

### What tools and/or resources are you adding to your support network?

Throughout this project, I became more comfortable working with the Raspberry Pi, GPIO Zero, Python StateMachine, SSH, and draw.io. I also gained experience using manufacturer documentation and hardware specifications to research and troubleshoot different technologies. These are resources I plan to continue using as I develop my programming and system architecture skills.

### What skills from this project will be particularly transferable to other projects and/or coursework?

The skills I gained in Python programming, troubleshooting, event-driven programming, and hardware and software integration will be useful in future projects. Since I am pursuing a career in cloud engineering, I found the process of comparing hardware architectures and planning for cloud connectivity particularly valuable. Understanding how devices collect, process, and transmit data will also be beneficial when working with IoT and distributed systems.

### How did you make this project maintainable, readable, and adaptable?

I organized the thermostat logic into separate methods with specific responsibilities and included comments explaining the purpose of the code I implemented. Using descriptive names and a state machine made the program easier to follow and troubleshoot. Separating the temperature monitoring, LED controls, button inputs, display management, and serial communication also makes it easier to modify individual parts of the program without having to rewrite the entire application.
