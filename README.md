# FPGA-PacMan
Pac-Man style arcade game implemented on a Cyclone-V FPGA using System Verilog.
Project Overview
A complete, fully functional Pac-Man style arcade game architected and implemented directly on a Cyclone-V FPGA. Written entirely in System Verilog, this project bypasses traditional software execution by rendering graphics and processing game logic directly at the hardware level
System Architecture & Key Features
• Custom VGA Display Pipeline: Engineered precise hardware timing controls to output video signals directly to a VGA monitor.  
• Sprite Bitmap Rendering: Implemented ROM-based memory storage and retrieval for real-time character and maze generation.  
• Multi-FSM Game Logic: Developed complex Finite State Machines (FSMs) to concurrently manage game states, continuous keyboard peripheral integration, and real-time collision detection.  
• Hardware Debugging & Verification: Executed comprehensive testing and signal verification to ensure seamless hardware functionality and logic correctness
Tech stack & Tools 
Hardware: Cyclone-V FPGA  
• Hardware Description Language (HDL): System Verilog  
• Development & Simulation Tools: Intel Quartus Prime, ModelSim
