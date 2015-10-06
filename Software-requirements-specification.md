# Introduction

## Purpose

Firewall for managing processes in Linux.

## Project scope

Study new technology, work in team, gaining experience in driver development.

# Overall Description

## Product features

* Blacklist of processes.
* List of currently running processes.
* Add process to blacklist.
* Remove process from blacklist.
* Add process which is not running to blacklist by path.
* Kill process.
* Display information about the selected process in the process list.

## User documentation

* Test plan.
* Code documentation.
* UI documentation.
* Diagram of the application architecture.
* Presentation.

# System Features

## Files

* **AFFL_black_list**<br/>A file that contains the list of processes which should be added to the blacklist.
* **AFFL_command**<br/>A file used for communication between the UI and the driver.

## Actions

* **Add to blacklist**<br/>Adds the selected process to blacklist.
* **Remove from blacklist**<br/>Removes the selected user from the user program, the process of the file that should be stored blacklist.
* **Add process which is not running to blacklist by path**<br/>Adds the path of an executable into the blacklist.
* **Kill process**<br/>Kill the selected process.
* **Display information about the selected process in the process list**<br/>Output information about the selected process.

# UI Requirements

The application must have user interface with two forms.

## The first form

* A list of all running processes.
* A list of the blocked processes (the blacklist).
* Information about the selected process.
* Five action buttons:
  + Update the list of processes.
  + Add the selected process to the blacklist.
  + Remove the selected process from the blacklist.
  + Kill the selected process.
  + Open the second form.

## The second form

* An input field to enter the path to the executable file.
* A button to add the executable file to the blacklist.

# Communication Interfaces

Communication between the user-level program and the kernel-level driver is implemented using files (see System Features). Documentation for the user-kernel interface must be provided.

# Limitations

* Root access is required for the operation.
* Only full paths to executable files should be supported, not the base names of the executable files.
* Only Linux OS must be supported (e.g., Ubuntu 12.04).
* Minimum required Linux Kernel version: 3.11.