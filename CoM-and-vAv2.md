CoM and vAv2 is used to separate a single OBJ containing several markers into a group of marker meshes, and to calculates the centroid of each resulting mesh. CoM uses center of mass calculations. vAv2 uses the average position of vertices. CoM is a more robust measure of the center of a marker, but the mesh must be closed (no holes).

<img width="344" height="145" alt="04_XMAPartial02" src="https://github.com/user-attachments/assets/9e83d2f7-7b3b-496c-93ee-cc5d93da914e" />
<img width="87" height="53" alt="01xromm266shelf02" src="https://github.com/user-attachments/assets/88af17aa-c95c-47f0-9c32-15841486817f" />

Steps
1. Select the marker object.
2. Click either Center of Mass(CoM) or Vertex Average(vAv2).

A group of all marker centroids is created with their respective marker mesh as a child of the centroid.
CT Marker export2(Ctex2) is immediately opened.

Before:
<img width="694" height="589" alt="07_vAvg2CoMBefore" src="https://github.com/user-attachments/assets/c8806e28-68b8-4ed0-86d3-91a4663ee547" />

After:
<img width="1216" height="591" alt="07_vAvg2CoMAfter" src="https://github.com/user-attachments/assets/c43e1347-b091-4d54-8a32-56013cb933a7" />


