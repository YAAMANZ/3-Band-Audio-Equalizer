# Overview
## Problem
Sound output has limits and may not always be perfect. Sometimes the bass may be muddied or there will be clipping high notes.

## Objective
Create a tool that will alter the treble, bass, and mid of a sound file. 

## The Mathematical plan
Take some input _x(n)_, break it up as necessary to be scaled by gains _g<sub>B</sub>_, _g<sub>M</sub>_, and _g<sub>T</sub>_, then produce output _y(n)_. 
