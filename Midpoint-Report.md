# Midway Report - KLT Tracker

## Upcoming Schedule
| Date       | Task      |
|------------|-----------|
| Apr 15     | Extract Out Template Images from Dataset(Jes), Make sure "sequantial" version is correct on dataset(Charlotte) |
| Apr 17     | Parellelize Jacobian Calculations(Both)          |
| Apr 19     | Parellelize Hessian Calculations(Jes), Parellelize Least Squares Calculations(Charlotte)            |
| Apr 23     | Parallelize Corner Detection for Feature Point Identification           |
| Apr 27     | Performance Tweaking - Cache Hits/Memory Access(Jes), Assignment of Feature Points(Charlotte)         |
| May 1      | Performance Tweaking - Incorporation of Multiple Images(Both)          |
| May 5      |Make Final Report (Jes & Charlotte)           |

## Progress 
Progress has mainly been assessment of the project. Because optical flow is actually quite a big range of topics(dense optical flow vs. sparse, additional features on top(Ex. object tracking, adding additional data to track objects better...etc)), thus some time was used to read research papers and determine the most appropriate variation for this project. Limitations in libraries we could use and datasets also came up. 

Overall, I think we will be able to reach our original proposed goal for the variant of the algorithm we have chosen. 
- Located relevant datasets to demo/test on
    - We wanted to add multi-image KLT tracker --> Need to locate a dataset that is suitable for KLT(no change in target) that has multiple target
    - Found:
        - [RX Racing Drone FPV](https://www.youtube.com/watch?v=Sv8BzW01x-Y)
        - [Dirt Track Racing Fpv drone chase](https://www.youtube.com/watch?v=kTgzYlg3spc)
        - [FPV drone chases factory stocks at Mt Pleasant Speedway 8-5-2022](https://www.youtube.com/watch?v=ySextrNL7zY)
- Decided to focus on openMP implementation + multiple objects
    - There is already a CUDA impl for KLT in the CUDA vision library
        - We can have benchmark for comparison without having to implement it
    - No such similar for even classical(dense) optical flow with openMP
- Located relevant openMP resources/starting points
    - OpenMP itself has no support for matrix operations(multiplication, least squares) or image operations(loading, convolution)
    - Found several related repos we can build off of 
    - Will need to break the above down even more(most impl use opencv..etc to some extent for the math)
## Potential Issues
- Due to datasets available, possible that results won't be very very accuracte 
    - Most object tracking datasets are tested on more advanced trackers

## Presentation Details

- Graph
    - Speedups - on single target, multiple targets
        - Against sequential c++ version
        - Against numpy python version
- DEMO - live calculations tracking targets in a video
    - Can show on laptop
    - Hopefully we can show a demo using a live video (of around a minute in length) tracking multiple objects such as in the RX drone racing video. 