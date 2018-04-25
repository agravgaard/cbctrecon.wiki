# Future plans (Part of Ph.D. project)
* WEPL visualization methods, as in [Gorgisyan et al. 2016](https://www.tandfonline.com/doi/figure/10.1080/0284186X.2017.1287950?scroll=top&needAccess=true)
* [gPMC CUDA-version](http://iopscience.iop.org/article/10.1088/0031-9155/60/6/2257/meta) support (Probably during the fall 2018)
* Contour visualization and propagation from planCT to deformCT and corrCBCT

# Probably far future plans (Wish list)
* OpenCL implementation of the forward-projection used in the scatter correction. To eventually remove CUDA dependency, [because](https://www.youtube.com/watch?v=_36yNWw_07g), [because](https://twitter.com/StreamHPC/status/988697636952735744), because CUDA limits compiler options, because [OpenCL runs on almost any hardware](https://streamhpc.com/blog/2011-12-29/opencl-hardware-support/) and because OpenCL gives slightly better performance (on my 980M GPU) for the back-projection, so the same could be expected the other way.
* Move to ITK 5 when Plastimatch supports it.
* Move from [OpenCL C to OpenCL C++](https://github.com/OpenCL/OpenCLCXXPortingGuidelines/blob/master/OpenCLCToOpenCLCppPortingGuidelines.md)
