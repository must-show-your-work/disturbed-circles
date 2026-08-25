+++
title = "Whom do you serve?"
date = 2026-08-25
+++

> {{ youtube(id=9b_lAhksnPqYyu1s) }}

The goal, ultimately, it so 'solve' balance by experimentation. `uruk` learns to play optimal D&D by self-training via
`lurtz`, `orthanc` records an analog of "Elo" score based on an open arena model. You create an encounter and let it
fight hundreds or thousands of times against 'perfect' players, and determine how it fairs against different party and
power compositions.

I intend to integrate this with FoundryVTT at some point and allow it to manage combat to some extent directly; the GM
sets an encounter, simulate it against their player's party composition, and then adjust the agent to modify difficulty
on the fly.

It's also just a pretty fun data problem, the design of `lurtz` is cool as it is intended to be runnable on the GPU
directly.

`lurtz` is _also_ a fully autonomous project. I wrote precisely none of it's code (and it definitely _looks_ like
agent-written code), but instead spent quite a long time building a 
