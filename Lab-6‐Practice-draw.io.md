# How to Create a Diagram Using draw.io

**draw.io (diagrams.net)** is a diagramming tool used to create network layouts, flowcharts, and technical diagrams. The following steps demonstrate how to create and export a basic Virtual Cloud Network (VCN) layout.

**Step 1 — Open draw.io**

Open **[app.diagrams.net](https://app.diagrams.net/)** in a web browser. If prompted, select a location for storing diagram files.

**Step 2 — Create a blank diagram**

Go to **File → New**, select **Blank Diagram**, enter a suitable file name, and click **Create**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-01-new-blank-diagram.png" alt="Create a new blank diagram in draw.io" width="850">
</p>
<p align="center"><em>Figure 1 — Create a new blank diagram in draw.io</em></p>

**Step 3 — Save the editable diagram**

Save the diagram as a **`.drawio` (XML)** file using a clear name and an appropriate location. This format allows the diagram to be opened and edited later.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-02-save-drawio-file.png" alt="Save the diagram in editable draw.io format" width="850">
</p>
<p align="center"><em>Figure 2 — Save the diagram in editable draw.io format</em></p>

**Step 4 — Explore the shapes panel**

On the left, locate the **General** shapes library. It contains rectangles, circles, connectors, arrows, and other basic elements used to build diagrams.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-03-shapes-panel.png" alt="Available shapes in the left-hand panel" width="700">
</p>
<p align="center"><em>Figure 3 — Available shapes in the left-hand panel</em></p>

**Step 5 — Build the initial layout**

Drag the required shapes from the left panel onto the canvas. For this example, use a large rectangle for the **VCN** and smaller rectangles for the **public** and **private** subnets. Position the shapes neatly to make the layout easy to understand.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-04-build-diagram-layout.png" alt="Arrange shapes to form the initial network layout" width="850">
</p>
<p align="center"><em>Figure 4 — Arrange shapes to form the initial network layout</em></p>

**Step 6 — Add labels**

Double-click a shape and enter its name, such as **VCN**, **Public Subnet**, or **Private Subnet**. Include CIDR information where appropriate.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-05-add-shape-text.png" alt="Add text inside a shape" width="540">
</p>
<p align="center"><em>Figure 5 — Add text inside a shape</em></p>

**Step 7 — Format the diagram**

Select a shape and use the **right-hand formatting panel** to adjust its text color, fill color, border color, and line style. Apply consistent colors and text sizes so related components are easy to identify.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-06-format-shapes-and-text.png" alt="Adjust text, border, and background colors" width="850">
</p>
<p align="center"><em>Figure 6 — Adjust text, border, and background colors</em></p>

**Step 8 — Export the finished diagram**

After completing the layout, select **File → Export as → PNG**. Review the export settings, export the image, and save it to the required location. Keep the `.drawio` file as the editable source.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-07-export-diagram-as-png.png" alt="Export the completed diagram in PNG format" width="850">
</p>
<p align="center"><em>Figure 7 — Export the completed diagram in PNG format</em></p>

**Step 9 — Review the completed VCN layout**

The completed diagram illustrates a VCN with CIDR block `10.0.0.0/16`, divided into two non-overlapping subnets: **Public Subnet (`10.0.0.0/24`)** and **Private Subnet (`10.0.1.0/24`)**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/drawio-08-sample-vcn-layout.png" alt="Example of a completed VCN diagram" width="740">
</p>
<p align="center"><em>Figure 8 — Example of a completed VCN diagram</em></p>

**Note:** This is a simplified layout illustrating diagram creation in draw.io. The arrows to the Internet and VPN are conceptual, not a complete OCI routing or security configuration.
