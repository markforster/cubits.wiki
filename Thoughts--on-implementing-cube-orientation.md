> [!NOTE]  
> This is currently a place to brain dump my thinking. Once I've fleshed out an algorithm for handling orientation I'll tidy up this document

## Latest Thoughts 22/11/23 @ 21:43
1) Take the Colour
2) Get the layer normal for the colour
3) Get the vertex for the target normal (Top, Bottom etc...)

// CN[X, 0, 0] > TN[0, X, 0] = ROLL

// CN[0, X, 0] > TN[0, X, 0] = PITCH | ROLL(IF 90)

// CN[0, 0, X] > TN[0, X, 0] = PITCH

// CN[X, 0, 0] > TN[X, 0, 0] = ROLL | YAW(IF 90)

// CN[0, X, 0] > TN[X, 0, 0] = ROLL

// CN[0, 0, X] > TN[X, 0, 0] = YAW

// CN[X, 0, 0] > TN[0, 0, X] = YAW

// CN[0, X, 0] > TN[0, 0, X] = ROLL

// CN[0, 0, X] > TN[0, 0, X] = YAW | ROLL (IF 90)

## Thinking through the problem

Rough Idea of how the ICube interface would want to implement orientation OR how a direct call to [orientFaceToDirection](https://github.com/markforster/cubits/blob/3-implement-orientation-to-allow-cube-to-be-oriented-around-any-2-faces/src/lib/orientateFaceToDirection.ts) might look

### Requirements
Get the normal for a colour

Move <Some Colour> to some <Normal> without disturbing <Normal <Some Colour>>
Move <Some Colour> to some <Normal<Some Colour>> without disturbing <Normal <Some Colour>>

Checks normals and throws exception if not possible!!
MOvements can be overridden but could throw exception
Colours and Normals should always be determined porgrammatically!

If no disturbance provided assume keep front face!
If no disturbance provided and MUST disturb FF, do it!

The below assumes
a) We'd determine what the current front face is to prioritise it!

### Various states the cube can be in, implied actions and outcomes

#### Orientation : W @ U / G @ F / O @ L

Move W L(R) / DD Yellow - Will throw error!

Move W L(R) - Will choose Roll to preserve F

Move W L(R) / DD G - Will Roll to preserve G @ F

Move W L(R) / DD B - Will Roll to preserve B @ B

Move W F(B) / DD G - Error? or override!?

Move W D - will Roll to preserve F

Move W D / DD G will Roll to preserve G @ F

Move W D / DD B will Roll to preserve B @ B

Move W D / DD O will Pitch to preserve O @ L

Move W D / DD R will Pitch to preserve R @ R

#### Orientation : W @ F / B @ T / O @ L

Move W L(R) / DD Yellow - Will throw error!

Move W L(R) - Will Roll as W @ F. only way to go!

Move W L(R) / DD G - Irrelevant as W @ F so will Roll! only way to go!

Move W L(R) / DD B - Irrelevant as W @ F so will Roll! only way to go!

Move W F(B) / DD G - Will Roll to keep G @ B

Move W F(B) / DD B - Will Roll to keep G @ B

Move W D - will Pitch as W @ F. only way to go!

Move W D / DD G - Throw error!

Move W D / DD B - Throw error!

Move W D / DD O will Pitch to preserve O @ L

Move W D / DD R will Pitch to preserve R @ R

#### Orientation : W @ L / B @ T / R @ F

Move W L - Ignored already there

Move W R - Will ROLL to not D R @ F

Move W R / DD R(O) - Will ROLL to not D R @ F (O @ B)

Move W R / DD B(G) - Will YAW to not D B @ U (G @ D)

Move W D - Will ROLL to not D R @ F

Move W D / DD R(O) - Will ROLL to not D R @ F (O @ B)

Move W U - Will ROLL to not D R @ F

Move W U / DD R(O) - Will ROLL to not D R @ F (O @ B)

Move W U / DD B(G) - Throws error as Blue is at top (or green)

Move W F - Moves to F - requires YAW

Move W B - Moves to B - requires YAW

#### Rules should apply to ANY colour!!!

Colour should be converted into normal to do operations on! stop referring to colour

However, optional to say "move white to red"

If its possible i.e. its not yellow then should move it!

However, optional to say "move white to red DD B" would roll! if W@F, B@U, O@L

However, optional to say "move white to red DD B" would pitch! if W@F, B@L, O@D

#### Assume white at front / Red on top
Move White Top > ? and DD > Yellow.. throws exception as yellow will always be disturbed!

Move White Left > ? and DD > Yellow.. throws exception as yellow will always be disturbed!

Move White Right > ? and DD > Yellow.. throws exception as yellow will always be disturbed!

Move White Bottom > ? and DD > Yellow.. throws exception as yellow will always be disturbed!

Move White Back > ? and DD > Yellow.. throws exception as yellow will always be disturbed!

Move White > Left

Move White > Top & DD > Blue
