
# Ray Binning Research Notes

## Intro to ray binning
This is the Frostbite talk it seems to start on slide 19.
https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s91023-it-just-works-ray-traced-reflections-in-battlefield-v.pdf
  
I saw Unity present on this, but I can't find that talk, he talks about it here too, check time 29:25
https://www.youtube.com/watch?v=wbuvrAdNtmQ

I attached my poster as https://github.com/IllRendering/RayTracing/raw/master/Papers/deferred%20rt%5B3870%5D.pdf , but the blurb in binning intersections should say  this (reflects the changes I made after we submitted it):

"We have implemented a binning traversal scheme. The traversal pass counts ray visits to each cell. We prefix sum the counts, and a per ray cell pair kernel looks up each prefix by cell id and packs each pair an at array offset according to the prefix. This packs pairs with a common cell adjacent to each other. In this manner we attain the same effective layout as with sorting by cell, except that this approach is extremely rapid, incurring minimal overhead since a traversal is reduced to an increment and a store."

I don't know if this worth publishing anymore, but there are some things I'd like to be able to answer about ray binning which I cannot.

1. What is the most efficient (low overhead) way of implementing ray binning? 
2. With RTX, how does a program deal with ray state, there can be a lot of it. I have a hunch that SOA layouts will help here. 
3. Where does ray binning breakdown and cause more overhead than it's worth i.e. can I just bin before every divergent operation? 
4. What are the implications of binning on callable shaders, what if my material system is implemented as callable shaders. If your student can rigorously answer all of these, that's something they should submit to HPG. Everybody needs to know this stuff.

## Background Reading

In terms of background, the student might read Understanding the Efficiency of Ray Traversal on GPUs for background on efficient GPU ray tracing, and then Architecture Considerations for Tracing Incoherent Rays for more on the coherence problem. 

Timo Aila and Samuli Laine (the authors of those) were really the architects of the RTX hardware. RTX hardware is solving a similar problem to binning. RTX in some ways is using a counter, just like we did, counting how many rays hit a sub-portion of the BVH (treelet), but then instead of doing a global binning on everything they just use special hardware to bring a part of the BVH (treelet) onto the chip when it's counter is high. We bin so that all the rays touching X or doing Y, touch X and do Y together. RTX will queue rays up to the exact same effect. In fact, an arch friend of mine showed that you could use RTX for shader/thread coherence, as we do with binning if you had more hardware exposed. What it is that you are binning off, be it a material id, a shader id, or a location in space, you could treat the same way RTX treats treelets. For example, if 32 rays have requested material id 5, launch a warp with material id 5 as it's a parameter. 

The last paper, kind of connects it all together Megakernels Considered Harmful: Wavefront Path Tracing on GPUs which is a way to use queues to achieve what we do with binning. There is no support for this from any GPU or API vendor, so it's roll your own which is why there is an opening for a definitive and impactful study. IMO.

If the student wants to see the insides of a hardware ray tracing engine like RTX built around treelets and queues, the paper attached is the go-to. They can ignore the reduced precision math stuff. See 
https://github.com/IllRendering/RayTracing/raw/master/Papers/skeely1%5B3871%5D.pdf

Some advice on how to read papers:

1. https://cseweb.ucsd.edu/~wgg/CSE210/howtoread.html

2. http://www.eecs.harvard.edu/~michaelm/postscripts/ReadPaper.pdf


## Setting up Experiments

For an experimental codebase: Chris Wyman has tutorial code available built on falcor, then Falcor it'self has a path tracer project that is usable.
http://intro-to-dxr.cwyman.org/ 

https://github.com/NVIDIAGameWorks/Falcor  
