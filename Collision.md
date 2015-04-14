##What's the best way to do collision?

**Bounding Boxes**: Check if bounding boxes collide. There's Axis Aligned Bounding Box, and then there's Oriented Bounding Box.

**Separating Planes**: If there can be a plane that completely divides two objects on its two sides, then these two objects are not colliding.

##How to optimize?

**Pruning**: Early stage of collision detection. Check with rough methods (e.g. BB) first, then compare in detail

**Spatial Partition**: Split the space into cells. Only check collison for these in the same cell. Great for fixed elements.