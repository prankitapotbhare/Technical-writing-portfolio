# IWLARS User Manual

**Version:** 1.0  
**Last Updated:** September 18, 2025  
**Developed by:** Quantnueral Pvt. Ltd.

-----

## 1. Introduction

### Purpose and Functionality

The Intelligent Wagon Load Analysis & Reporting System (IWLARS) is a desktop application designed to process 3D point cloud scans of freight trains. Its core purpose is to automate the analysis of wagon loads to determine key metrics such as volume, weight, load balance, and overall status (e.g., empty, loaded, overloaded).

The application provides a user-friendly interface to:

  * Load and preprocess raw 3D scan data.
  * Automatically segment the train into individual wagons.
  * Analyze each wagon for critical load metrics.
  * Generate comprehensive PDF reports with detailed analytics and visualizations.
  * Optionally store analysis results in a cloud-based Firebase database for centralized access and record-keeping.

### System Requirements and Dependencies

To ensure proper functionality, the following system requirements must be met:

  * **Operating System:** A 64-bit version of Windows is required. The installer will prevent installation on 32-bit systems.
  * **Hardware:** A modern multi-core processor and at least 8 GB of RAM are recommended for efficient processing of large point cloud files.
  * **Dependencies:** The application installer packages all necessary software libraries and dependencies, including but not limited to:
      * PyQt6 (for the user interface)
      * Open3D (for core point cloud processing)
      * NumPy, SciPy, Pandas (for data analysis)
      * ReportLab, WeasyPrint (for PDF report generation)
      * Firebase Admin SDK (for cloud connectivity)

No manual installation of these libraries is required if using the provided setup executable.

-----

## 2. Installation Guide

### Step-by-Step Installation

1.  **Run the Installer:** Locate and double-click the `IWLARS_Setup_v1.0.exe` file. You may be prompted by Windows to grant administrative privileges; please accept to continue.
2.  **License Agreement:** Read and accept the license agreement to proceed.
3.  **Select Installation Type:** You will be presented with three installation options:
      * **Full:** Installs the main application, all configuration files, and documentation. (Recommended)
      * **Compact:** Installs only the main application files necessary for operation.
      * **Custom:** Allows you to manually select which components to install (e.g., application, configuration, documentation).
4.  **Select Destination:** Choose the directory where you want to install IWLARS. The default location is typically within `C:Program FilesIWLARS`.
5.  **Create Shortcuts:** You will have the option to create shortcuts on your desktop and in the Quick Launch bar for easy access.
6.  **Begin Installation:** Review your selections and click "Install" to begin copying the files.
7.  **Complete:** Once the installation is finished, you can choose to launch IWLARS immediately.

### Configuration Settings

For the application to function correctly, especially with cloud features, ensure the following configuration files are present in the installation directory:

  * **`config/settings.yaml`:** This is the main configuration file that controls all processing parameters. It must be present for the application to start. You can edit this file to add new material types and their densities.
  * **`.env`:** This file should contain environment-specific keys, particularly for connecting to cloud services like Firebase and Cloudinary.
  * **`config/iwlars-firebase-adminsdk-fbsvc-....json`:** This is the service account key file required to authenticate with Google Firebase. Without this file, the "Store results in Firebase" feature will be disabled.

-----

## 3. User Interface Overview

The main window of the IWLARS application is divided into three primary sections: the **Control Panel** on the left, and the **Analysis Results** and **Live Log** panels on the right.

### Annotated Interface Elements

1.  **Point Cloud File:** A read-only field displaying the full path of the selected input file.
2.  **Browse Button:** Opens a file dialog to select the point cloud scan you wish to analyze.
3.  **Train ID:** A text field where you must enter a unique identifier for the train being analyzed.
4.  **Material Type Dropdown:** A combo box to select the type of material loaded in the wagons. This list is populated from the `config/settings.yaml` file.
5.  **Density Display:** Shows the density (in kg/m³) of the currently selected material, which is used for weight calculations.
6.  **Firebase Checkbox:** An option to upload the final analysis reports (JSON and PDFs) to the Firebase cloud storage. This will be disabled if the application fails to initialize the Firebase service.
7.  **Start Processing Button:** Begins the analysis workflow. The button text changes to "Processing..." and becomes disabled during operation.
8.  **Progress Bar:** Appears during processing to provide real-time feedback on the current stage and overall progress.
9.  **Analysis Results Panel:** This area is updated after a process completes. It shows the final status (Success/Failed), total processing time, number of wagons analyzed, and provides buttons to open the generated PDF reports.
10. **Live Log Panel:** Displays detailed, real-time logging messages from the application's backend. This is useful for monitoring the process and diagnosing issues.
11. **Status Bar:** Provides contextual information, such as the currently loaded file or the final status of a completed task.
12. **Menu Bar:**
      * **File > Exit:** Closes the application.
      * **View > Toggle Theme:** Switches the UI between a light and dark theme for user comfort.

-----

## 4. Feature Documentation

### Step-by-Step Operational Procedures

Follow these steps to perform a standard wagon load analysis:

1.  **Launch IWLARS:** Open the application using the desktop shortcut or Start Menu entry.
2.  **Select a Scan File:** Click the **"Browse"** button. Navigate to and select the point cloud file for the train scan. The file path will appear in the "Point Cloud File" field.
3.  **Enter Train ID:** In the "Train ID" field, type a unique identifier for this scan (e.g., "TRAIN_SCAN_20250918_A").
4.  **Specify Material:** From the "Material Type" dropdown, select the material that the wagons are carrying. Observe that the density label updates accordingly. This selection is crucial for accurate weight estimation.
5.  **Choose Storage Option:** If you want to save the results to the cloud, ensure the **"Store results in Firebase"** checkbox is ticked. This requires a working internet connection and proper configuration.
6.  **Start the Analysis:** Click the **"Start Processing"** button. The controls in the left panel will be disabled, and the progress bar will appear, showing the current status (e.g., "Preprocessing...", "Segmenting wagons...", "Generating PDF reports..."). You can monitor detailed progress in the Live Log panel.
7.  **Review the Results:** Once the analysis is complete, the "Analysis Results" panel will update.
      * If **successful**, it will display the total processing time and the number of wagons found. Buttons will appear allowing you to **"Open Detailed PDF Report"** and **"Open Summary PDF Report"**. Click them to view the reports in your system's default PDF viewer.
      * If **failed**, it will display an error message. Refer to the Live Log and the Troubleshooting section for more details.

-----

## 5. Troubleshooting

| Issue / Error Message | Probable Cause | Solution |
| :--- | :--- | :--- |
| **Configuration Error** on startup | The `config/settings.yaml` file is missing or corrupted. | Verify that `settings.yaml` exists in the `config` folder within the application's installation directory. Restore it from a backup if necessary. |
| Firebase checkbox is grayed out and says **"(Unavailable)"** | The Firebase service account JSON key is missing, invalid, or there is no internet connection. | Ensure the Firebase JSON key file is present in the `config` directory and that your `.env` file is correctly configured. Check your internet connection. |
| **"Input Error: Please select a point cloud file."** | You clicked "Start Processing" without selecting a file. | Click the "Browse" button and select a valid point cloud data file before starting. |
| **"Processing Failed: No wagon segments identified."** | The input point cloud is of poor quality, does not contain discernible wagon shapes, or the segmentation parameters in `settings.yaml` are not tuned for the scan. | Use a different, higher-quality scan. If the scan is valid, an advanced user may need to adjust the segmentation parameters in the `settings.yaml` file. |
| Application crashes or fails to build an executable mentioning **PyQt5** | A library conflict exists between PyQt5 and PyQt6. | This is a development-time issue. The build process is configured to explicitly exclude PyQt5 to prevent this. If encountered, ensure your environment is clean. |
| The generated PDF report **cannot be found**. | An error occurred during the report generation phase, or file permissions are preventing the file from being saved. | Check the Live Log for specific errors related to "WeasyPrint" or "ReportGenerator". Ensure the application has write permissions in its own `data/reports` directory. |
| The installer fails with the message **"requires a 64-bit version of Windows."** | You are attempting to run the installer on a 32-bit operating system. | IWLARS requires a 64-bit version of Windows to run. You must install it on a compatible machine. |

-----

## 6. Frequently Asked Questions (FAQ)

**Q: What point cloud file formats does IWLARS support?** A: The application supports several common formats, including `.pcd`, `.ply`, `.las`, `.laz`, and `.csv`.

**Q: Where are the output reports and processed files saved?** A: All output is saved within a `data` folder in the application's installation directory. PDF and JSON reports are saved in `data/reports/`, and processed point clouds for each wagon are saved in `data/processed/main/`. Note that this directory may be cleared upon uninstallation.

**Q: Can I process multiple train scans at once?** A: No, the current version of the GUI is designed to process one point cloud file at a time.

**Q: How can I add a new material type (e.g., "Gravel") to the dropdown list?** A: You can add new materials by editing the `config/settings.yaml` file. Navigate to the `analytics -> material_densities` section and add a new entry with the material name and its density in kg/m³. For example:

```yaml
analytics:
  material_densities:
    Coal: 1346
    Iron Ore: 2300
    Gravel: 1680 # New entry
```

Restart the application for the change to take effect.

**Q: Is an internet connection required to use IWLARS?** A: An internet connection is only required if you wish to use the "Store results in Firebase" feature. All local processing and report generation can be done completely offline.

**Q: What does the file association during installation do?** A: The installer associates the `.pcd` file extension with IWLARS. This allows you to potentially open `.pcd` files directly with the application in the future and assigns them the IWLARS icon.