# Midway Report - KLT Tracker

## Link URL to Page
https://github.com/La-Shallot/418-final-proj/wiki/Progress-Update

## Upcoming Schedule
| Date       | Task      |
|------------|-----------|
| Apr 15     | Extract Out Template Images from Dataset() (Charlotte) </br>  |
| Apr 17     | Parellelize Jacobian Calculations    (Jes)      |
| Apr 19     | Parellelize Hessian Calculations (Charlotte), Parellelize Least Squares Calculations  (Jes)          |
| Apr 23     | Parellelize image processing (Jes & Charlotte)          |
| Apr 27     | Finish all parallelizations (Jes & Charlotte)           |
| May 1      | Create graphs (Charotte) & Demo (Jes)         |
| May 5      |Make Final Report (Jes & Charlotte)           |



## Progress 
- Located relevant openMP resources/starting points
    - OpenMP itself has no support for matrix operations (multiplication, least squares) or image operations(loading, convolution)
    - Found several related repos we can build off of 
    - Will need to break the above down even more (most impl use openCV..etc to some extent for the math)
    - Instead of openCV we will write out own versions of math functions
    - Started on a sequential algorithm (based on CV lecture slides) still implementing
- Located relevant datasets to demo/test on
    - We wanted to add multi-image KLT tracker --> Need to locate a dataset that is suitable for KLT(no change in target) that has multiple target
    - Found:
        - [RX Racing Drone FPV](https://www.youtube.com/watch?v=Sv8BzW01x-Y)
        - [Dirt Track Racing Fpv drone chase](https://www.youtube.com/watch?v=kTgzYlg3spc)
        - [FPV drone chases factory stocks at Mt Pleasant Speedway 8-5-2022](https://www.youtube.com/watch?v=ySextrNL7zY)
        - F1 Helicopter Race Footage is continuous and lengthy
- Decided to focus on openMP implementation
    - There is already a CUDA implementation for KLT in the CUDA vision library: https://www.cs.cmu.edu/~myung/publication/iccvw09b.pdf 
    - No such similar work for optical flow with openMP so we wish to create the first

## Potential Issues
- Due to datasets available, possible that results won't be very very accurate 
    - Most object tracking datasets are tested on more advanced trackers


## Deliverables
We believe we can deliver graphs and demos of our results. Hopefully, we can show such tracking on live racing footage. The graphs we will aim to have ready first and it will be very nice to have a few demos to show. 
We will not be focusing on a CUDA approach as discussed in our proposal since it already exists.

- Graph
    - Speedups - on single target, multiple targets
        - Against sequential c++ version
        - Against numpy python version
- DEMO - live calculations tracking targets in a video
    - Can show on laptop
    - Hopefully we can show a demo using a live video (of around a minute in length) tracking multiple objects such as in the RX drone racing video. 

## Concerns
KLT has not been implemented with OpenMP yet so we have yet to see why that may be the case/what challenges come with using OpenMP to do so,