# Midway Report - KLT Tracker

## Upcoming Schedule
| Date       | Task      |
|------------|-----------|
| Apr 15     | Extract Out Template Images from Dataset() </br>  |
| Apr 17     | Parellelize Jacobian Calculations          |
| Apr 19     | Parellelize Hessian Calculations, Parellelize Least Squares Calculations            |
| Apr 23     | Parellelize           |
| Apr 27     |           |
| May 1      |           |
| May 5      |Make Final Report (Jes & Charlotte)           |

Make sure your project schedule on your main project page is up to date with work
completed so far, and well as with a revised plan of work for the coming weeks. As by this
time you should have a good understanding of what is required to complete your project,
I want to see a very detailed schedule for the coming weeks. I suggest breaking time down
into half-week increments. Each increment should have at least one task, and for each task
put a person’s name on it.

## Progress 
- Located relevant openMP resources/starting points
    - OpenMP itself has no support for matrix operations(multiplication, least squares) or image operations(loading, convolution)
    - Found several related repos we can build off of 
    - Will need to break the above down even more(most impl use opencv..etc to some extent for the math)
- Located relevant datasets to demo/test on
    - We wanted to add multi-image KLT tracker --> Need to locate a dataset that is suitable for KLT(no change in target) that has multiple target
    - Found:
        - [RX Racing Drone FPV](https://www.youtube.com/watch?v=Sv8BzW01x-Y)
        - [Dirt Track Racing Fpv drone chase](https://www.youtube.com/watch?v=kTgzYlg3spc)
        - [FPV drone chases factory stocks at Mt Pleasant Speedway 8-5-2022](https://www.youtube.com/watch?v=ySextrNL7zY)
- Decided to focus on openMP implementation
    - There is already a CUDA impl for KLT in the CUDA vision library
    - No such similar for even optical flow with openMP

## Potential Issues
- Due to datasets available, possible that results won't be very very accuracte 
    - Most object tracking datasets are tested on more advanced trackers

• One to two paragraphs, summarize the work that you have completed so far. (This should
be easy if you have been maintaining this information on your project page.)
• Describe how you are doing with respect to the goals and deliverables stated in your
proposal. Do you still believe you will be able to produce all your deliverables? If not,
why? What about the ”nice to haves”? In your milestone writeup we want a new list of
goals that you plan to hit for the poster session.
## Presentation Details

- Graph
    - Speedups - on single target, multiple targets
        - Against sequential c++ version
        - Against numpy python version
- DEMO - live calculations tracking targets in a video
    - Can show on laptop
    - Hopefully we can show a demo using a live video (of around a minute in length) tracking multiple objects such as in the RX drone racing video. 