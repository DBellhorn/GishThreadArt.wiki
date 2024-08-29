# Basic Overview
## Digital Photos
Digital photos are composed of many small, colored squares called pixels.  Viewed from a distance they sort of blend together fooling our eyes into only seeing the larger image.  Zoom in far enough and they become visible.  This extreme closeup of my eye is a good example.

![Showing individual pixels when zooming into an image](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/pixels_lines_short.jpg)
Greatly enlarging a portion of this photo containing my eye makes the individual pixels visible.

## Pixel Darkness
My next step was to arrange all the pixels from a digital image across the frame surface surrounded by nails.  Drawing a line between any two nails will then cross over some portion of those pixels.  Rather than trying anything fancy at this point, I decided on a brute force approach.  This means drawing lines from our current location to every other nail.

![Visual demonstration of how a square becomes darker overall with more overlapping threads](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/thread_overlap.jpg)

## Photo Interpretation
Using a single color thread produces in a greyscale image by covering pixels with different amounts of thread.  No thread lets the white background show.  It darkens as each thread hides a portion of that white.   This appears as varying shades of grey to our eyes.  At least until the white is completely hidden becoming black.

My next step was to arrange all the pixels from a digital image across the frame surface surrounded by nails.  Drawing a line between any two nails will then cross over some portion of those pixels.  Rather than trying anything fancy at this point, I decided on a brute force approach.  That means drawing lines from our current location to every other nail.

![Pixels and lines within a nail circle](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/pixels_and_lines.jpg)
Pixels on the left, lines on the right.  Separated so each is more easily seen.

## Scoring Lines
We can compare how each pixel would be effected by moving along those line.  Black pixels are improved while white pixels become too dark.  Adding up those changes provides a score for the line.  That lets us choose which path is best to run thread along.

![Visual example of line scoring](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/line_scores.jpg)
Second line wins!  Actual scoring is more complex that adding up black pixels, but this conveys the core concept.

## Creating An Image
Once we know the highest scoring line, all the overlapped pixels get their values updated.  That way checking future lines know to ignore any which already reached their target color.

Then we repeat all those same steps beginning with the nail at the end of our selected line.  This looping behavior continues until it either reached the specified number of lines or all potential lines produce failing scores.

![Original photo and resulting thread drawing](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/comparison.jpg)
**Left:** Original image.    **Right:** One of my first successful tests.

# Threads
## Line Definitions
The preview image is designed to simulate what actual thread stretched across a frame.  A copy can be saved at this point if you simply wanted a virtual version, but our real prize is a simple text file containing all nail IDs in order of thread connections.

![Showing how lines are defined by nail ID](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nail_pattern2.jpg)
Not as pretty to view as the simulated image, but these numbers let you create a physical version.

## Nail Arrangement
The first nail is placed at the very bottom center of the frame.  Their ID numbers increase in a counter-clockwise direction.

_To be completely honest, I got this math wrong.  My original intention was to begin at the top, center of the frame.  Nail ID numbers would then increase moving in a clockwise direction.  You know, just like an actual clock’s numbers.  Once I realized my mistake, I did not feel potentially introducing other errors to the already working logic was worth switching._

![How nails should be arranged into a circle](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nail_layout.jpg)

## Wrapping Thread
All that remains is to wrap thread around nails in the provided order.

To be truly accurate, the thread should first be tied onto nail #2 and wrapped around nail #1.  This ensures correct alignment between the first two actual nails.  Though I have not experimented on how it looks in reality yet.

#Implementation Details
The following sections dig deeper into the logic utilized while implementing the preceding concepts into a functioning application.  They are geared more toward programmers seeking context for the source code, but hopefully are still useful for a wider audience.  Everything is in the same general order as how the app processes an image.

## Nail Diameter
My initial application considered lines beginning and ending at nail locations.  In reality those positions define the center of each nail ignoring their width.

![Treating nail positions as points](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nails_zero.jpg)
Treating nail positions as points.

Ultimately thread must be wrapped around a nail’s circumference offsetting the start and end points.  Ignoring that reality provided a few attractive benefits.  Especially considering the surrounding logic would be identical 

* **Simplified equations:** While I love math as much as the next programmer, development time was extremely limited due to the GISH deadline.  Reducing effort toward writing and debugging code as much as possible was considered a priority over faithful simulation.

* **Reduced path count:** Two lines traversing between identical end points would be indiscernible to viewers.  We can therefore ignore nail pairs with existing connections during later iterations.

* **Potentially useful:** Use of nails was implied by the GISH item description.  However alternate methods of thread retention could prove practical to myself or others in the future.

## Wrapping Direction
More free time was available after [GISH](https://gish.com) completed allowing this nail issue to be resolved.  Moving path end points to tangents of each nail was fairly straightforward.  This does introduce another issue for consideration though.  A total of four paths are possible depending on which direction thread is wrapped around each nail.

![Limiting how thread is wrapped around nails](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nail_wrapping.jpg)
**Left:** All four possible ways to wrap thread around two nails.  **Right:** Always wrapping clockwise allows only two paths.

Considering all four paths may lead toward more accurate results.  However I was already concerned about keeping track of several thousand nail indexes while manually placing thread.  In an effort to maintain some sanity, my decision was to always wrap thread in a clockwise direction.

This still allows multiple paths between nails covering different pixels.  In fact, most of my test resulted in no duplicate pixel coverage with bidirectionality.  The nails I purchased are 1.7 mm in diameter.  Stretching my test images across a 600 mm diameter frame produced pixels around 0.5 mm across.  One or two pixels are therefore left untouched between both lengths of thread.

![Showing how thread will not cover all pixels between nails](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/missed_pixels.jpg)

Current versions of the app accurately model wrapping thread around nails.  However the original point calculations are still accessible by entering a nail diameter of zero.  One practical use would be passing thread through holes in the frame, wrapping them around nails on the frame’s backside, then re-emerging from the hole.  Alternative pathing created by inserting the thread in one hole and emerging from a different hole might produce interesting results.  Additional logic supporting that design may be incorporated in the future.

![Visualization of thread wrapping around individual nails](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nails_onepointfive.jpg)
Routing thread around each nail’s circumference.

## Nail Count
A combo box limits available nail counts to values based on easily divisible degree separation.  Honestly this is a completely arbitrary restriction.  Initial mental images of the various simulation tasks were simpler to imagine that way.  All math utilized during implementation are based on radians, so there is no practical reason to maintain those counts.

Converting the UI to a text box allowing arbitrary numbers as with the other fields is relatively low risk.  Ideally this would be accompanied by additional error checking.  Spending time testing that functionality was not deemed worth the trade off, but it is likely one of the first enhancements included in future versions.

# Optimizations
## Impossible Paths
Another optimization is ignoring paths which are impossible to duplicate with physical thread and nails.  This becomes a potential issue when connecting any nails not directly neighboring each other.  Thread wrap directionality is once again a relevant factor.  Start and end points on nails’ sides closest to the frame center always have sufficient clearance.

![Clearance between nails](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nail_clearance3.jpg)
Plenty of space available for thread.

Moving to the opposite nail sides is where reality rears it’s ugly head.  Other nails located between any two desired nails might become obstacles blocking the connecting thread’s path.

![Intermediate nails blocking thread](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/nail_clearance6.jpg)
Identifying a clear path is more difficult on the opposing nail sides.

Calculating a minimum distance between nails guaranteeing clearance for thread must consider nail diameter, nail separation, and theoretically thread diameter.  Currently the logic ignores thread diameter assuming it is negligible, but that may require further consideration if a more physically substantial medium than sewing thread becomes desirable. 

## Line Traversal
Slope is utilized as a straightforward method of traversing along thread paths.  Deltas for X and Y axis are normalized based on the largest value.  Stepping a single pixel along that axis moves only a portion of a pixel’s width on the other.  Significant alignment errors may occur based upon exactly where our start and end points are located within their respective pixels.  Introducing a buffer of additional pixels in both directions along our shorter axis ensures full coverage.

![Determining which pixels are covered by a thread](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/line_traversal.jpg)
Identifying pixels lying along a thread’s path.

This logic provided a balance of desired results, minimal effort of implementation, and acceptable performance.   Indeed the initial version tested every pixel located within an axis-aligned bounding box containing the line.  Switching reduced total image processing duration from around 15 minutes to 40 seconds.

## Pixel Intersection
Detecting which pixels are intersected by a thread path is based on a circle fully containing the pixel.  First the shortest distance from the pixel’s center to the line is calculated.  A simple comparison of this value against the circle’s radius identifies whether an they overlap.  A side effect being thread not physically covering a given pixel may still be considered effecting it’s color value.

![Pixel coverage estimated by treating them as circles](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/pixel_intersect_radius.jpg)
While all actual intersections are found, near misses may also be considered successes.

## Thread Density
An estimated percentage of pixel coverage by a length of thread is required.  It is based on a configuration value named thread density.  In essence this signifies the number of threads required to completely cover a pixel.

Digital images are instantiated from the Bitmap class available through Microsoft’s .Net libraries.  Color values are represented with 8 bit accuracy.  Everything is treated as greyscale during thread calculations providing a maximum value range of 256.

> Users are allowed to submit full color images.  A simple conversion to greyscale is performed prior to all other processes.  Red, green, and blue values are just totaled and averaged.

Each simulated pixel is initialized with an inverted greyscale value obtained from the source image.  This results in:
* Full black = 255
* Full white = 0
* Grey is somewhere in-between

Maximum effectiveness of thread then becomes 256 divided by the thread density value.

![Approximating thread density](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/thread_density_color.jpg)

Every time a thread is detected overlapping a pixel, it’s coverage effectiveness is subtracted from that pixel’s color value.  Transitioning into negative numbers indicates the desired greyscale value has been achieved and is becoming too dark.  The algorithm takes this into consideration when scoring for potential lines.

Adjusting thread density produces visual changes to the final image.  Small values tend to produce extremely minimal representations barely reminiscent of the original photo.  Increasing the value quickly produces more identifiable results.  However there does not appear to be a single “correct” density level.  Users are encouraged to experiment until it achieves their aesthetic expectations.

![Results of different density values on the same image](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/thread_density_examples.jpg)

## Offset Compensation
Determining color effectiveness of a thread utilizes an exponential curve based on the shortest distance to a pixel’s center.  _(That distance is already available from intersection calculations.)_  The offset distance is normalized, inverted, and squared.  Multiplying that result by the maximum coverage percentage as determined from thread density produces a final value applied to the pixel.

As a result lines passing near the center of pixels receive much higher scores.  This is quite accurate while treating our pixels as circles.  However errors are expected for physical, square pixels.  No consideration of intersection angle is performed, so lines barely clipping a corner are treated identically as when traversing in parallels with the sides.  Actual effect on final visuals seems negligible thankfully.

![Estimating pixel coverage percentage by a thread](https://github.com/DBellhorn/GishThreadArt/blob/master/assets/thread_offsets.jpg)