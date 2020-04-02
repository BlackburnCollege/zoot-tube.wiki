# Overview
A collection of key value pairs which indicate which settings of a video should be changed and to what. Additionally, it specifies the time the settings should take affect. If a Video Settings Profile is marked as temporary, (just) before it is applied, the program should read & store the current values of the to-be-modified properties and schedule a new Video Settings Profile to be applied at the given expiration. Note that reading the old properties needs to occur "just in time" since another video settings profile may alter the video settings at any time up till the Video Settings Profile is applied.
# Structure
```
{
start    : Date | null //null implies immediate. 
end      : Date | null //null implies permanent/no need to undo
settings : Object      //key/value pairs of actual video settings
}
```