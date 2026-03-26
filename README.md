This repository contains a two-part Conky configuration designed to replicate the aesthetic of a system fetch tool (like Fastfetch or Neofetch) directly on your desktop. It provides a comprehensive overview of your hardware, software, and desktop environment settings. 
## Features

The configuration is split into two primary components:
1. System Information (1.rc)

A detailed text-based dashboard aligned to the top left of your screen. It displays:

    Hardware: CPU usage/frequency, GPU model, display resolution, sound sink, and Memory/Swap usage.

    Storage: Used and total disk space for the root directory.

    Software: OS distribution, Kernel version, package count, and Shell/Terminal info.

    Desktop Environment: Active DE, Window Manager, and system themes (GTK, Icons, Cursors, Fonts).

    Uptime & Age: System uptime and the "age" of the OS installation in days.

    Color Palette: A visual ANSI-style color bar for terminal aesthetics.

2. Image Display (image.rc)

A secondary module aligned to the top right.

    Functions as a dedicated container to display a custom logo or system image.

    Configured with a default size of 300x300 pixels.

## Prerequisites

To ensure all information displays correctly, you will need the following installed on your system:

    Conky: The lightweight system monitor.

    Fonts: * FiraCode Nerd Font (Primary UI font).

        JetBrainsMono Nerd Font (Referenced in Terminal section).

    Dependencies: * pactl (for Audio info).

        xrandr (for Display info).

        wmctrl (for Window Manager detection).

        lsb_release (for OS info).

        gsettings (for GNOME/GTK theme info).

## Configuration & Setup

    Extract the files to your preferred directory (e.g., ~/.config/conky/).

    Set your image path:
    Open image.rc and find the line:

    ${image <path to image> -p 0,0 -s 300x300}.
    Replace <path to image> with the actual absolute path to your desired logo or image.

    Run the configurations:
    You can launch both parts using the following commands:
    Bash

    conky -c ~/.config/conky/1.rc &
    conky -c ~/.config/conky/image.rc &

## Customization

    Positioning: Adjust gap_x and gap_y in both files to move the widgets around your screen.

    Colors: The main UI uses green, yellow, blue, and magenta for various sections. These can be edited in the conky.text block of 1.rc.

    Transparency: Both widgets are set to own_window_transparent = true to blend into your wallpaper.
