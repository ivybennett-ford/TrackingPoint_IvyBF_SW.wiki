# Welcome to the TrackingPoint_IvyBF_SW wiki!


## Introduction
This is a wiki! This a log of my participation in the development of the Sofwerx Ballistics Rail project. [Sofwerx](http://www.sofwerx.org) is an organization devoted to open-sourcing solutions to challenges faced by warfighters every day. My job for the Ballistics Rail is to explore the onboard TrackingPoint and the Freefly Movi Pro API. Furthermore, I am responsible for designing a potential jig to hold in place the TrackingPoint to the gimbal. 

## Local API
Movi is has an inhouse API, or application programming interface. The Freefly Movi Pro is equipped with a UART, which significantly cut down on issues with latency, loss of connectivity at range, and downlinking footage collected by TrackingPoint. A manual for installing and using the [wired control kit](https://docs.google.com/document/d/1qa3gVP6pLHrm3hnCwvvhwuEXsQqguN1mVEZPocE62hg/edit) is included here.
While the manual itself is [dense](https://freeflysystems.com/app/uploads/2016/10/MoVI_Pro_Manual_Revision_B.pdf) as all get out, it is accessible enough that any novice maker could find their way around it. This in itself is great! Movi encourages [makers](https://docs.google.com/document/d/16L65isO7Ifh3iWyqnqK69DHKzTWpJYlfl-hDMx7ABkY/edit#heading=h.xu33z8iy5tix) to use their software and get involved. They have even gone so far as to publish their API to allow for [total open-sourced-ness](https://docs.google.com/document/d/1eNkpmxHHc22ooSi0EKxd6F0UNi5H_kI13hzm_rTR8i0/edit#heading=h.855aj17okdm1), provided you have a really nice Freefly Movi gimbal to articulate it. Finally, Freefly compiled notes on the [Velocity Installation Kit](https://docs.google.com/document/d/1p07Qsav7vRJKuUCxo9bHuJ3pkUOJ8CtD92v53lb-FUY/edit). Once an Freefly user has installed the kit to the device, and implemented effective landing gear, data can be collected to improve the Movi experience. This could be highly effective for later testing. Finally, [new software standards](https://docs.google.com/document/d/1wCmwA43pr8ienBFm46D-PwgX9HFo0surBgx3MBcIKlo/edit#heading=h.iv4btsltlqn2) were released indicating updates to the Freefly system we are currently working with.


## Mechanical Considerations

So far, the biggest problem with stabilizing the tracking function of the TrackingPoint itself was the jittery effects of the gimbal. Previous designs consisted of a stepper motor and a 3D printed housing. In theory the 3D printed material would provide a smooth surface with minimal friction. From this intern's perspective, it can only be assumed that 