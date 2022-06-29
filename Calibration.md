Empirically evaluated translation between extrusion length (E) and motor rotation angle (in degrees):

**E ~= 0.025mm/degree**


Rotation in opposite direction is possible by use of retraction:


Instead of setting a negative value for steps/mm, you should set **INVERT_E0_DIR** (or **INVERT_E1_DIR**, etc.) to specify that the extruder motor should rotate in reverse.


