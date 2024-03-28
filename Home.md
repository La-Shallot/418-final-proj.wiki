
# Parallelizing Kanade-Lucas-Tomasi (Jessica Dai & Charlotte Wang)

## URL: [LINK](https://github.com/La-Shallot/418-final-proj/wiki/Home)
## Summary
The project is centered around the Kanade-Lucas-Tomasi algorithm. This is a computer vision algo used for object tracking. We will be implementing the algorithm using the OpenMP framework and CUDA framework to compare the performance on CPU vs GPUs. 

## Background

KLT is used to track objects across frames of a video. 

The algorithm this is based off of is the Lucas-Kanade algorithm, which is a general algorithm for tracking optical flow across a video sequence. The idea is that given a template, a smaller image of an object we want to track across the larger video, we can apply a parametized warp to the template, and match that to the image. To figure out exactly what the parameter of the warp is, we calculate the X and Y gradients across the image(by a convolution), and then updating the the wrap parameters accordingly. This process is iterated until the parameters converge. A graph of the operations involved in the process is below.  

![Lucas-Kanade Graph](https://github.com/La-Shallot/418-final-proj/blob/main/Pasted%20image%2020240327194518.png)

The main modification from the Lucas-Kanade algorithm for KLT is that the algorithm is now only run on pixels of interest. In most cases, these points are defined to be corners, which can be identified in an image by a Harris corner detector(which does so by convolution and then filtering on the convoluted values). 

## The Challenge
This problem is challenging because as seen by the diagram above, there are many potentially parallelization operations, but also many data dependencies that will need careful synchronization of the parallelization. 

The big places where parallelization is possible are the image convolutions, this involves many of the steps: calculating the gradients, calculating the warped gradients, and so on. Pixels are completely independent for these operations, thus they are highly parallelization. However, many of these steps have data dependencies, as seen in the flow chart above. These data-dependencies are far more convoluted than we have done for any class project in 418, and will thus need careful thinking to avoid deadlocks or starvation. 

Further, the work-splitting, either for OpenMP or CUDA, may not be done naiively, as we may be only operating on pixels that are identified as corners via the Harris corner detector(which is another convolution). Thus, load-balancing can be a potential issue we see occur. 

Many of the operations above are also somewhat complex matrix operations, of which we are not sure if there exists support for in OpenMP or CUDA. Depending on their existence, helpfulness, and performance, this implementation will be much easier/harder to do, as they will be quite a bit to implement on our own. 

Running on multiple image templates could also be interesting. In terms of parallelization, the templates could be entirely parallel. However, it may be possible to save on data loading, if work for multiple templates are interleaved together. However, this may incur higher memory usage costs, which could be detrimental especially for CUDA(fixed amount of total memory). 
## Resources
We will likely be utilizing just the Gates cluster for this project, although we may use higher core/more powerful GPUs if we have robust enough data for it. 

As for resources to build our implementations, we have found several relevant paper and projects:
- [Lucas-Kanade 20 Years On: A Unifying Framework](https://www.ncorr.com/download/publications/bakerunify.pdf)
- [Evaluation of an OpenMP Parallelization
of Lucas-Kanade on a NUMA-Manycore](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8645936&tag=1)
- [A C CUDA implementation of the Lucas Kanade Optical Flow Algorithm](https://github.com/dzungvpham/lucas_kanade_cuda)
- Charlotte's 16-385 KLT implementation

## Goals and Deliverables

### Plan to achieve goals:
- Working KLT algorithm in CUDA on single image template
- Working KLT algorithm in OpenMP on single image template
- Comparison and analysis of the 2 different approaches
    - Do we achieve better parallelism on CPU or GPU?
    - Analysis of memory access(ex. cache misses)
    - Analysis of load-balancing
    - Breakdown(computation time-wise) of the different steps of the algorithm
- 3X speedup over the sequential version
    - There may be some non-trivial work in finding a purely sequential version(most rely on libraries such as numpy, which takes advantage of vector ops)
    - This is based on the fact that GHC only has 8 cores, and there are signicant synchonization steps and data dependencies that make some sections inherently sequential

### Hope to achieve goals:
- KLT algorithm in CUDA on multiple image templates
- KLT algorithm in OpenMP on multiple image template
- Comparison and analysis of the 2 different approaches
    - Analysis of different optimizations possible with multiple images

### Possible Demo:
- If we can get the speedup high enough, it would be cool to showcase a real-time object tracker

## Platform Choice
For platform, we have chosen the Gates cluster, mainly because they can support for both CPU and GPU workloads. It will be convinient to be able to test both on the same setup. 

## Schedule

| Week            | Work |
|-----------------|------|
| Mar 27 - Apr 2  | - Find an apparoachable dataset to benchmark against. Read up more on the KLT algorithm(and various papers paralleizing it).     |
| Apr 3 - Apr 9   | - Identify appropriate CUDA libraries for matrix operations<br> - Start writing CUDA impl     |
| Apr 10 - Apr 16 | - Finish writing CUDA impl      |
| Apr 17 - Apr 23 | - Identify appropriate openMP libraries for matrix operations<br> - Start write openMP impl     |
| Apr 24 - Apr 30 | - Finish writing openMP impl      |
| May 1 - May 6   | - Analysis For Both + Writing Report     |
