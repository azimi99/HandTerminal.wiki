I like to call this the buffering fault tolerance mechanism. At this stage we need to be tolerant in detecting three main gestures: Fist for toggling pause and play, index finger for determining next or previous. 

Here's a proposed psuedo code for the fault tolerance mechanism:


```
create counters for fist, next and prev
initialize the counters to zero
set a fixed threshold to count (e.g. 30)

// repeat the following steps for first, next and prev
if gesture detected:
   increment counter for gesture
if count > threshold:
    perform action
    reset counter

set time out for resetting counter

```