# Project Report

[Project Final Report](https://docs.google.com/a/cs.washington.edu/document/d/1Uq1AYS2wcPR9o4cpGFcIc2SzdZ6xb9qvxUPs8CIpAQE/edit?usp=sharing)

# Project Synopsis

[Kinect Fusion](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf), in 2D, on a dataset (or datasets) from the [Radish Repository](http://cres.usc.edu/radishrepository/view-all.php). Implemented in Python with numPy/sciPy, including parsing from Carmen encoded data, and rendering the maps to png/gif.

# Intermediate Results

| Deadline | Expected Progress |
|----------|----------|
| Midterm  Meeting | Mapping (only) using Corrected Path and Scans to create SDF Map |
| Final Demo | SLAM using Uncorrected Path and Scans to create SDF Map |

# Weekly Status Updates

| W/C | Aims | Results |
|-----|------|---------|
| Nov 7 | Read [Kinect Fusion Paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf); Study TSDF Slides; Decide on code overview; Implement Data Parser | Papers read; parser coded |
| Nov 14 | Implement Local and Global TSDF for corrected log data | Local and Global TSDF working (with some assumptions) |
| Nov 21 | Midterm Meeting Nov 21; Understand Data Input Issues; Implement Global TSDF Extending; Start Looking at implementation without position assumptions  | |
| Nov 28 | | |
| Dec 5 | | |
| Dec 12 | Have the Demo Ready for Dec 14 |  |

# Links

- [Datasets with corrected paths](http://www.ipb.uni-bonn.de/datasets/)
- [CARMEN](http://carmen.sourceforge.net/home.html)
- [Radish Datasets](http://cres.usc.edu/radishrepository/view-all.php)
- [Intel Lab Dataset](http://cres.usc.edu/radishrepository/view-one.php?name=intel_lab)

# Papers

- [Kinect Fusion](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf)
- [Reliable Kinect-based Navigation in Large Indoor Environments](https://www.microsoft.com/en-us/research/publication/reliable-kinect-based-navigation-in-large-indoor-environments/)
- [A Generalized 2D and 3D Multi-Sensor Data Integration Approach based on Signed Distance Functions for Multi-Modal Robotic Mapping](https://www.researchgate.net/publication/267694565_A_Generalized_2D_and_3D_Multi-Sensor_Data_Integration_Approach_based_on_Signed_Distance_Functions_for_Multi-Modal_Robotic_Mapping)
- [A Volumetric Method for Building Complex Models from Range Images](http://graphics.stanford.edu/papers/volrange/volrange.pdf)

# Images

TSDF Seattle (without pose estimation)
![](https://raw.githubusercontent.com/wiki/lenary/robotics/seattle-surfaces.png)

TSDF Freiburg (without pose estimation)
![](https://raw.githubusercontent.com/wiki/lenary/robotics/freiburg101-surfaces.png)
