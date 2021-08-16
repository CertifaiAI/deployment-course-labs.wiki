## Context
Day 2 :
i can't install uvloop on windows OS.

Error raised :
RuntimeError: uvloop does not support Windows at the moment

![Image](https://user-images.githubusercontent.com/76983593/128959355-accc7e0e-7a9e-4849-ac77-b97f8b88601a.png)

## Solutions
Comment out `uvloop` in `requirements.txt`, and rerun the installation steps.