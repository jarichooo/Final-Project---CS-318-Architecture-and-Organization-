#  Vehicle Registration System – Assembly Language Final Project  
### This repository contains our Final Project for CS 318 Architecture and Organization, developed by Group 10 – BSCS 3A
### Code documentation: https://docs.google.com/document/d/1nwWKWlCxpdZqJL_AZDReOmDNePlPjx-Efkv52bCtKOE/edit?fbclid=IwY2xjawN5umlleHRuA2FlbQIxMQBzcnRjBmFwcF9pZAEwAAEeVM36cdkNdkSf1A7WXUQ8cBFpnUDDmcH2DINYBs2pHLyXhPRRYt4VnIDjbG0_aem_kEP4-u3zRABBgmzmIl1DtA&tab=t.0
###  Project Overview: 
The Vehicle Registration System is an Assembly program designed to manage vehicle records efficiently using modular programming techniques. It provides an interactive menu-driven interface where users can perform common database operations such as adding, deleting, searching, and displaying vehicle records.  
###  Core Features:
* Add Vehicle – Register a new vehicle with Owner Name and Plate Number  
* Delete Vehicle  By Plate Number  All vehicles by Owner Name
* Search Vehicle  By Plate Number  By Owner Name  Display Vehicles  Display all registered vehicles
* Display all vehicles belonging to a specific owner  
###  Key Concepts Demonstrated  
* Modular programming in Assembly
*  Menu-driven user interface
*  Data management using string and memory operations
*  Input validation and error handling
*  Efficient looping and conditional logic  
### 🧑‍💻 Group Members  
* Barja, Joshua Jericho D.  
* Israel, Renna  M.
* Montenegro, John Renzzo C.  
* Orias, Mark Joseph C.

## Methodology

The [vehicle registration source](vehicle_registration_system/vehicle_registration_system.asm) uses NASM-style x86 Assembly and C runtime input/output functions. A menu dispatches to separate add, delete, search, and display routines. Records store a plate number, owner name, and active flag in a fixed-size in-memory array with a declared capacity of 100 vehicles. String comparison and copying routines support searches and record management.

## Results and Limitations

The source implements vehicle registration, lookup by plate or owner, deletion, and tabular display. It also includes checks for blank entries, duplicate plate numbers, invalid menu selections, and full storage. Records are held in memory during the session; file or database persistence is not implemented. No automated test report or measured performance benchmark is included.

## Source, Data, and Documentation

- [Vehicle registration system](vehicle_registration_system/) contains the Assembly source and compiled artifacts.
- [Array and string learning task](Learning%20Task%20(Array%20and%20Strings)/) contains a supporting exercise.
- The code documentation is linked at the top of this README.
- No external dataset is required: users enter vehicle records at runtime. Use fictional owner names and plate numbers for demonstrations.

## Topics

`assembly` `x86` `nasm` `vehicle-registration` `modular-programming` `computer-architecture`
