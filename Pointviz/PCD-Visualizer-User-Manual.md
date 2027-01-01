# PCD Point Cloud Visualizer - User Manual

**Version:** 1.0  
**Last Updated:** September 18, 2025  
**Developed by:** Quantnueral Pvt. Ltd.

-----

## 1. Introduction

### Purpose and Functionality

The **PCD Point Cloud Visualizer** is a desktop application designed for the interactive visualization and analysis of 3D point cloud data. It provides a powerful and user-friendly interface to load, inspect, and manipulate large point cloud datasets.

**Key functionalities include:**

  * **Expanded File Support:** Load and view point cloud files in various formats, including `.pcd`, `.ply`, `.csv`, `.las`, and `.laz`.
  * **Advanced Visualization:** Render point clouds in a 3D environment with controls for point size, multiple color mapping modes (e.g., `Original`, `Height`, `Elevation`, `Distance`, `Normal`, `Curvature`), and various background styles including solid colors and gradients.
  * **Camera Control:** Easily navigate the 3D scene with preset views (Top, Front, Side, Isometric) and free-form mouse interaction.
  * **Data Analysis:** View detailed statistics of the point cloud, including geometric properties, point density, and coordinate ranges.
  * **Data Export:** Export the loaded point cloud to a file and capture high-resolution screenshots of the current view.
  * **LVX Conversion:** A built-in utility, accessible from the **Tools** menu, to convert Livox LiDAR `.lvx` files into the standard `.pcd` format.
  * **Customizable Theme:** Switch between a professional light theme and a high-contrast dark theme to suit your preference. The application can also auto-detect your system's theme on first launch.

### System Requirements and Dependencies

To run this application, your system must meet the following requirements:

  * **Operating System:** Windows 10/11, macOS, or a modern Linux distribution.
  * **Python:** Python 3.7 or newer.
  * **Graphics:** A graphics card with support for OpenGL 2.1 or higher. For systems with compatibility issues, the application can fall back to software-based rendering.
  * **Dependencies:** The following Python libraries are required:
      * `PyQt6`
      * `open3d`
      * `pyvista`
      * `pyvistaqt`
      * `matplotlib`
      * `numpy`
      * `pandas`
      * `laspy`

-----

## 2. Installation Guide

This guide provides step-by-step instructions for installing the **PCDVisualizer** application on a Windows computer using the provided setup executable. The installer packages the application and all its dependencies, so you do not need to install Python or any other libraries manually.

### System Requirements
* **Operating System:** A 64-bit version of Microsoft Windows is required. The installer will not run on 32-bit systems.

### Installation Steps
1.  **Download the Installer**
    * Obtain the installer file, named `PCDVisualizer_Setup_v1.0.exe`, from the official distribution source (e.g., the project's releases page).

2.  **Run the Installer**
    * Locate the downloaded `PCDVisualizer_Setup_v1.0.exe` file and double-click it to begin the installation process.
    * You may be prompted by User Account Control (UAC) to allow the app to make changes to your device. Click **"Yes"** to proceed.

3.  **Choose Installation Type**
    * The setup wizard will present you with several installation types.
        * **Full installation:** Installs all application components, including the main program, configuration files, and documentation. This is the recommended option for most users.
        * **Compact installation:** Installs only the main application executable.
        * **Custom installation:** Allows you to manually select which components to install.

    
4.  **Select Additional Tasks**
    * On the next screen, you can choose to create shortcuts for easier access:
        * **Create a desktop shortcut**.
        * **Create a Quick Launch shortcut**.
    * Check the boxes for the shortcuts you wish to create.

5.  **Complete the Installation**
    * Review your selected settings and click **"Install"** to begin copying the files.
    * Once the installation is complete, a final screen will appear. You can check the box for **"Launch PCDVisualizer"** to start the application immediately after closing the installer.
    * Click **"Finish"** to exit the setup wizard.

### Post-Installation
* **Launching the Application:** You can start PCDVisualizer from the **Start Menu**, or by using the desktop shortcut if you created one.
* **File Association:** The installer automatically associates `.pcd` (Point Cloud Data) files with the PCDVisualizer application. This means you can simply **double-click any `.pcd` file** on your computer to open it directly in the visualizer.

### Uninstallation
If you need to remove the application, you can do so through the Windows "Apps & features" (or "Add or remove programs") settings.
1.  Open the Windows Settings panel.
2.  Go to "Apps".
3.  Find **"PCDVisualizer"** in the list of installed programs, select it, and click **"Uninstall"**.
4.  Follow the on-screen prompts to completely remove the application and its associated Start Menu shortcuts. The uninstaller will also clean up temporary log and data folders.

## 3. User Interface Overview

The main window is divided into three primary sections: the **Control Panel** on the left, the **Visualization Panel** on the right, and the **Menu Bar** at the top.

### A. Control Panel

This panel contains all the tools to manage and adjust the point cloud visualization.

  * **File Information Group:**

      * **File Label:** Displays the name and point count of the currently loaded file.
      * **Progress Bar:** Appears during file loading to show progress.
      * **Load Point Cloud File Button:** Click this to open a file dialog and select a supported file (`.pcd`, `.ply`, `.csv`, `.las`, `.laz`) to load.

  * **Visualization Settings Group:**

      * **Point Size:** A slider to adjust the size of the points in the 3D view. The numeric value is displayed next to it.
      * **Color Mode:** A dropdown menu to change how points are colored. Options include `Original`, `Height`, `Elevation`, `Distance`, `Normal`, and `Curvature`.
      * **Background:** A dropdown menu to select the background style of the 3D viewer. Options include `White`, `Black`, `Gray`, and various gradients like `Gradient`, `Dark Gradient`, and `Sunset Gradient`.
      * **Show Normal Vectors:** A checkbox to toggle the display of normal vectors as small red arrows on the point cloud. (Requires normals to be present in the data).

  * **Camera Controls Group:**

      * **Reset View:** Resets the camera to the default isometric view, fitting the entire point cloud in the frame.
      * **Preset Views:** Buttons (`Top View`, `Front View`, `Side View`, `Isometric`) that snap the camera to standard orthographic or isometric perspectives.

### B. Visualization Panel

This panel uses tabs to display the point cloud and its associated data.

  * **3D View Tab:** This is the main interactive window where the point cloud is rendered.

      * **Rotate:** Click and drag with the left mouse button.
      * **Pan:** Click and drag with the middle mouse button (or Shift + Left-click).
      * **Zoom:** Use the mouse scroll wheel (or Right-click and drag up/down).

  * **Statistics Tab:** This tab provides detailed numerical information about the loaded point cloud, broken down into categories:

      * **Basic Information:** Point count, dimensions, and memory usage.
      * **Geometric Properties:** Centroid coordinates, bounding box volume, and point density.
      * **Features:** Information on whether the cloud contains colors, normals, or other attributes.
      * **Additional Statistics:** Detailed stats on coordinate distribution and distances from the centroid.

### C. Menu Bar and Status Bar

  * **Menu Bar:** Provides access to all application functions.
      * **File:** Open files, export data, take screenshots, and exit.
      * **Tools:** Access utilities, such as the **Convert LVX to PCD** tool.
      * **View:** Control camera views and toggle the application's theme (Light/Dark).
      * **Help:** Display information about the application.
  * **Status Bar:** Located at the bottom of the window, it displays the current application status (e.g., "Ready," "Loading file...").

-----

## 4. Feature Documentation

### Loading a Point Cloud

1.  Click the **Load Point Cloud File** button in the Control Panel or go to **File > Open Point Cloud File** (`Ctrl+O`).
2.  In the file dialog, navigate to and select your `.pcd`, `.ply`, `.csv`, `.las`, or `.laz` file.
3.  Click **Open**.
4.  The progress bar will appear while the file is being loaded and processed. Once complete, the point cloud will render in the **3D View** tab, and the file information and statistics will be updated.

### Adjusting Visualization

  * **Change Point Size:** Drag the **Point Size** slider. The 3D view updates in real-time.
  * **Change Color Mode:** Select an option from the **Color Mode** dropdown.
      * **Original:** Uses the colors embedded in the file. If none exist, it will be a default gray.
      * **Height/Elevation:** Colors points based on their Z-axis value, using different colormaps (`viridis` and `terrain` respectively).
      * **Distance:** Colors points based on their distance from the cloud's center.
      * **Normal:** Colors points based on the orientation of their normal vectors (XYZ mapped to RGB).
      * **Curvature:** Applies a color map based on an estimation of local curvature.
  * **Toggle Normals:** Check the **Show Normal Vectors** box to see the orientation of each point's normal.

### Exporting Files and Screenshots

  * **Export Point Cloud:** If you have modified the point cloud, you can save it by going to **File > Export Point Cloud...** (`Ctrl+E`). You can save it as a `.pcd` or `.ply` file.
  * **Take Screenshot:** To save the current 3D view as an image, go to **File > Take Screenshot...** (`Ctrl+S`). You can save it as a `.png` or `.jpg` file.

### Converting LVX to PCD

The application includes a tool to convert `.lvx` files from Livox LiDAR sensors.

1.  From the menu, navigate to **Tools > Convert LVX to PCD...** (`Ctrl+L`).
2.  The **LVX to PCD Converter** dialog will open.
3.  Click **Browse...** to select your input `.lvx` file.
4.  Click **Browse...** to select the output directory where the `.pcd` file will be saved.
5.  Optionally, specify a filename. A default is generated from the input file.
6.  Choose your **Conversion Options**:
      * **Output Format:** `Binary (Compressed)` is smaller and faster to load. `ASCII` is human-readable.
      * **Include Reflectivity Data:** If checked, reflectivity values will be saved as color data in the `.pcd` file.
7.  Click **Convert**. A progress bar will show the status.
8.  Upon completion, a success message will appear. You will be asked if you want to load the newly created file.

-----

## 5. Troubleshooting

| Issue                               | Possible Cause                                                                          | Solution                                                                                                                                              |
| ----------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Application does not start.** | A required dependency is not installed.                                                 | Run the `pip install ...` command from the **Installation Guide** again inside your activated virtual environment to ensure all libraries are installed. |
| **3D view is black or shows error.** | Outdated graphics drivers or an incompatible graphics card.                             | 1. Update your graphics card drivers to the latest version.<br>2. The application includes environment settings to fall back to software rendering if needed. |
| **Visualization is very slow.** | The point cloud is very large, or your computer has limited graphics processing power.  | Try loading a smaller point cloud file to confirm. Performance is dependent on system hardware.                                                       |
| **"Unsupported file format" error.** | The file is corrupted or not a valid `.pcd`, `.ply`, `.csv`, `.las`, or `.laz` file.                        | Verify the file format and integrity. For `.csv` files, ensure they contain columns that can be interpreted as X, Y, and Z coordinates.                                       |
| **CSV file loads incorrectly.** | The script could not automatically infer the X, Y, Z coordinate columns.                | Ensure your coordinate columns are named 'x', 'y', 'z' or are the first three columns in the file for best results.                               |
| **LVX conversion fails.** | The `.lvx` file is corrupted, empty, or uses an unsupported internal data type.           | Try another `.lvx` file. The converter supports common Livox data types (0, 1, 2, 3), but not all.                                                   |

-----

## 6. Frequently Asked Questions (FAQ)

**Q: What file formats can I open?** A: You can directly load Point Cloud Data (`.pcd`), Polygon File Format (`.ply`), Comma-Separated Values (`.csv`), and LiDAR Data Exchange (`.las`, `.laz`) files. You can also convert `.lvx` files to `.pcd` using the built-in tool.

**Q: My point cloud loaded, but it's just gray. Why?** A: This means the source file does not contain embedded color information. You can use the **Color Mode** dropdown to apply pseudo-coloring based on geometric properties like height or distance.

**Q: How do I reset the view if I get lost while navigating?** A: Click the **Reset View** button in the Camera Controls group, or go to **View > Reset Camera** in the menu bar. This will re-center and fit the entire point cloud in the 3D view.

**Q: Can I measure distances in the 3D view?** A: Version 2.0 of the application focuses on visualization and statistical analysis. Direct measurement tools are not included in this version.

**Q: How do I switch to Dark Mode?** A: Go to the menu bar and select **View > Toggle Theme** (`Ctrl+T`). The application will instantly switch between light and dark themes. The application also attempts to detect and apply your system's default theme on its first launch.