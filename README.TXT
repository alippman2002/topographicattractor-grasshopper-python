Software Required: Rhino 8 (Units- Inches), Grasshopper 1.0.0008

Reference Render.png to see an application of the design tool.

This grasshopper patch takes in any amount of input curves (open or closed) and any amount of attractor curves, allowing for parametric development. The width of the 3D structures can be rapidly configured within the patch, along with the variable scaling caused by the attractor curves. This patch efficiently creates the 3D assets needed to print an organic topographic structure on fabric. Input the design curves into the Crvs component and configure the width and minimum height. Then input the attractor curves into the AttractorCrvs component and adjust the OscillationMagnitude slider to change the oscillation scale of the design. The final design can be baked into Rhino in the end of the patch.

Use ContourDevelopment.gh with any .3dm file to begin developing with curves.