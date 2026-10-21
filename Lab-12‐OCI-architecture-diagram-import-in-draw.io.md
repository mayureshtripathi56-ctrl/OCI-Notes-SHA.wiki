# Importing OCI Architecture Icons into draw.io

This guide explains how to download the official **Oracle Cloud Infrastructure (OCI) Architecture Diagram Toolkit** and load its service icons into **draw.io (diagrams.net)** for creating OCI architecture diagrams.

**Step 1 — Search for the OCI Architecture Diagram Toolkit**

Open [Google](https://www.google.com/) and search for:

`oci architecture diagram toolkit`

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-01-search.png" alt="Search for the OCI Architecture Diagram Toolkit on Google" width="850">
</p>

Open the result titled **OCI Architecture Diagram Toolkits** from the **Oracle Help Center**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-02-search-result.png" alt="Select the official Oracle Architecture Diagram Toolkits search result" width="850">
</p>

**Step 2 — Open the official Oracle toolkit page**

The Oracle documentation page provides the toolkit in **PowerPoint**, **draw.io**, and **Visio** formats. For this procedure, use the **draw.io** version.

Official page: [OCI Architecture Diagram Toolkits](https://docs.oracle.com/en-us/iaas/Content/General/Reference/graphicsfordiagrams.htm)

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-03-oracle-toolkit-page.png" alt="Official Oracle documentation showing available architecture diagram toolkit formats" width="850">
</p>

**Step 3 — Download the draw.io toolkit**

Click **draw.io** to download the compressed toolkit file. The downloaded file shown here is named **OCI-Style-Guide-for-Drawio.zip**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-04-select-drawio.png" alt="Select draw.io on the Oracle documentation page to download the toolkit" width="850">
</p>

**Step 4 — Locate the downloaded ZIP file**

Open **File Explorer → Downloads** and find **OCI-Style-Guide-for-Drawio.zip**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-05-downloaded-zip.png" alt="Find the Oracle draw.io toolkit ZIP file in Downloads" width="850">
</p>

**Step 5 — Extract the ZIP file**

Right-click the ZIP file, choose **Extract All**, and complete the extraction. Open the newly extracted **OCI-Style-Guide-for-Drawio** folder. The ZIP file and extracted folder may have similar names, so select the **regular folder**, not the compressed file.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-06-extracted-folder.png" alt="Identify the extracted OCI Style Guide for Drawio folder" width="850">
</p>

**Step 6 — Identify the OCI Library file**

Open the extracted folder and then the inner **OCI Style Guide for Drawio** folder. Locate the file named **OCI Library**. On Windows, it may be displayed as a **Microsoft Edge HTML Document** if file extensions are hidden.

Leave the file in this folder; it will be selected from within draw.io.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-07-toolkit-contents.png" alt="Locate the OCI Library file within the extracted toolkit" width="850">
</p>

**Step 7 — Open draw.io**

In a web browser, go to **[https://app.diagrams.net/](https://app.diagrams.net/)**. Open an existing diagram or create a blank diagram to access the editor.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-08-open-drawio.png" alt="Open the draw.io web application" width="850">
</p>

**Step 8 — Import the OCI Library from the device**

In the draw.io editor, select **File → Import from → Device**, as shown in the screenshot. A file selection window will open.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-09-import-device.png" alt="Choose File, Import from, and Device in draw.io" width="850">
</p>

**Step 9 — Browse to the extracted toolkit folder**

In the file selection window, navigate to **Downloads**, open **OCI-Style-Guide-for-Drawio**, and then open **OCI Style Guide for Drawio**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-10-browse-downloads.png" alt="Open Downloads in the draw.io file selection window" width="850">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-11-locate-library.png" alt="Browse to the OCI Style Guide for Drawio folder" width="850">
</p>

**Step 10 — Select and open OCI Library**

Select **OCI Library** and click **Open** to load it into draw.io.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-12-open-library.png" alt="Select the OCI Library file and click Open" width="850">
</p>

**Step 11 — Verify that the OCI icons are available**

After loading, **OCI Library** appears in the left-hand shapes panel. It contains icons for OCI services such as **Compute**, **Block Storage**, **Object Storage**, **Virtual Cloud Network** and **Internet Gateway**.

Drag the required icons onto the drawing canvas, arrange them, and connect them to create an OCI architecture diagram. Save the completed diagram using **File → Save as**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-icons-13-imported-library.png" alt="OCI Library loaded in the draw.io left-hand shapes panel" width="330">
</p>


**Note:** draw.io also provides **File → Open Library from → Device** specifically for custom shape-library files (commonly `.xml`). If the **Import from** option does not load the OCI icons as a sidebar library in a different draw.io version, try **Open Library from → Device** and select the compatible library file. Avoid selecting the separate **OCI Architecture Diagram Toolkit** sample-diagram file when the goal is to load the **OCI Library**.


