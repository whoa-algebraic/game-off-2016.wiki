This page contains our basic terms and their meanings to ensure everybody is using the same bricks to build the house.

***

**Pixel:** The smallest unit.

**Tile:** A 64x64 `pixel` square. (*@Chris might add some extra info*)

**Door:** A special *(group?)* of tile*(s?)* which can connect interconnect with an other `door` in an other `room`. `Door`s are placed on the edge of `room`s. A `room segment` can only have one `door` per side.

**Room segment:** This is a _supposed_ screen size. A `room segment` is `X`x`Y` rectangle of `tile`s. This can be hanled as the unit of `room`s' dimensions (*@Chris should replace `X` and `Y` with actual values*)

**Room:** A predefined tile setup which is an `A`x`B` rectangle of `room segment`s, where `A,B = {1,2,3}`.

**Level:** A procedurally generated map of `room`s where `room`s are connected by `door`s on opposite side of the `room`s