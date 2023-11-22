1) We start by getting the layer normal (Vertext) for a colour.. Lets say the colour was white. By default that would be at the top.
2) We then get the target normal (vertex) for the side we want to move to! Let say Left side.

That gives us CN[ 0, 2, 0 ] and a TN[ -2, 0, 0]. 

2.5) Some points amount what constitutes a Pitch, Roll or Yaw

[ X, X, 0 ] = ROLL

[ 0, X, 0 ] = PITCH | ROLL ! YAW

[ 0, X, X ] = PITCH

[ X, 0, 0 ] = ROLL | YAW ! PITCH

[ X, 0, X ] = YAW

[ 0, 0, X ] = PITCH | YAW ! ROLL


3) We then convert these to masks: CN[ 0, X, 0] and TN[ X, 0, 0] as follows:

// CN[ X, 0, 0 ] > TN[ 0, X, 0 ] = ROLL                // We Can lock [ 0, 0, X ]

// CN[ 0, X, 0 ] > TN[ 0, X, 0 ] = PITCH | ROLL(IF 90) // We Can lock [ X, 0, X ]

// CN[ 0, 0, X ] > TN[ 0, X, 0 ] = PITCH               // We Can lock [ X, 0, 0 ]


// CN[ 0, X, 0 ] > TN[ X, 0, 0 ] = ROLL                // We Can lock [ 0, 0, X ]

// CN[ X, 0, 0 ] > TN[ X, 0, 0 ] = ROLL | YAW(IF 90)   // We Can lock [ 0, X, X ]

// CN[ 0, 0, X ] > TN[ X, 0, 0 ] = YAW                 // We Can lock [ 0, X, 0 ]


// CN[ X, 0, 0 ] > TN[ 0, 0, X ] = YAW                 // We Can lock [ 0, X, 0 ]

// CN[ 0, 0, X ] > TN[ 0, 0, X ] = YAW | PITCH (IF 90) // We Can lock [ X, X, 0 ]

// CN[ 0, X, 0 ] > TN[ 0, 0, X ] = PITCH               // We Can lock [ X, 0, 0 ]

According to these rules it would mean that the only component of a vertex we could lock would be R[ 0, 0, X ]. This is our Result Mask (R)

If a Normal was provided as a lock and it does not match that mask ^^ (R) then we can either throw an exception OR ignore it!?

Example 1:
// R[ X, 0, 0] & R[ 0, 0, X] are not compatible

// R[ X, 0, 0] & R[ 0, X, X] are not compatible

// R[ X, 0, 0] & R[ X, 0, 0] are compatible

Example 2:

Given CN[ 0, X, 0 ] > TN[ X, 0, 0 ] = R[ 0, 0, X ]

Only directly opposite faces provide 2 components of a vertex that can be available to lock. so if we lock 1 we remove it from the mask and that would leave the remaining as the only option to move...

WIP... @markforster to finish

