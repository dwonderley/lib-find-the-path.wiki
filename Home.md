## Summary
<p>This module provides a library that performs system-agnostic path planning calculations for two-dimensional, square grids. Hex support may be implemented in the future if there is demand for it.</p>

<p>This module is a work in progress, but I have tested it extensively. If you find bugs or have questions, comments, or requests, please don't hesitate to leave me a comment here or on the FVTT discord.</p>

## Functionality
<p>A Point class that is agnostic to grid size. The Point class provides ways to calculate distances, rotations, and neighbors. It has constructors for the FVTT Token class, pixel coordinates, or Point coordinates. It can also return a set of contiguous Points if a token has width/height > 1.</p>

<p>A PathManager class that provides two ways of calculating paths. First, there are the two static methods: one that finds a path between two Points and one that finds paths from a block of configuration data. However, it also provides a way of finding paths between tokens. The addToken method finds and stores the path between two tokens, origin and target.</p>

<p>A Path class that uses A* to find the optimal path. Path also provides convenient methods to help make use of the data.</p>

<p>Line of sight and collision detection. The A* algorithm is implemented such that tokens will not move through walls or on top of other tokens.</p>

<p>This module supports tokens with dimension > 1.</p>

## Example
A 2x2 token of width and height 100 px is on the canvas. The grid size is 50 px. Its top-left corner is located at (600, 800). To find between it and the mouse cursor (1200, 1800), you could do something like:

```
const token = canvas.tokens.get (id);
const path = await PathManager.pathToPoint (getPointFromToken (token), getPoint (1200, 1800), getTokenWidth (token), getTokenHeight (token));
```

If you're looking for a path to a region, you can find that with:

```
const token = canvas.tokens.get (id);
// Top left corner of a tile. You may need to do some handling to snap the mouse corner to the correct corner.
const mouse = canvas.app.renderer.plugins.interaction.mouse;
const local = mouse.getLocalPosition(canvas.app.stage);
const regionOrigin = getPoint (local.x, local.y);
const regionWidth = 1;
const regionHeight = 5;
const maxDist = 10; // Could be Infinity
const path = await PathManager.pathFromData ({
  "originSet": getPointSetFromToken (token),
  "destSet": getPointSetFromCoord (regionOrigin.x, regionOrigin.y, regionWidth, regionHeight),
  "token": token,
  "movement": maxDist
});
console.log (path.path);
```
Either of these will return a collision-free path from start to end, if it exists. If a path does not exist, it will still return a path. The "valid" flag indicates whether a path was found.

I am currently using this path planner in a combat automation module I am developing. Here are some code snippets on how it is achieved.

```
export class Mook
{
constructor (token_)
{
  ...
  this._pathManager = new PathManager ()
}

async sense ()
{
  this.pathManager.clear ();
  ...
  for (let target of this.visibleTargets)
    this.pathManager.addToken (this.token, target, this.movement);
}

planTurn ()
{
  ...
  const targets = this.viableTargets;
  ...
  // Of type Target
  const target = Behaviors.chooseTarget(this, targets);
  ...
  // It gets the path for to the mooks's target, retrieves the set of Points between
  // the token and nearest point along the path that is target.range distance away,
  // and moves tile-by-tile along the path.
  // (It will need to handle line of sight eventually, but it's rare enough to be todo)
  this.pathManager.path (target.id).within (target.range).forEach (p => {
    if (this.point.equals (p))
      return;

    this.plan.push ({
      actionType: ActionType.MOVE,
      cost: 1,
      data: p,
    });
  });
  ...
}
...
get viableTargets ()
{
  let meleTargets = [];
  let rangedTargets = [];

  if (this.mookModel.hasMele)
    meleTargets = this.visibleTargets.filter (e => {
      return this.isTargetReachable (e, this.mookModel.meleRange)
    });

  if (this.mookModel.hasRanged)
    rangedTargets = this.visibleTargets.filter (e => {
      return this.isTargetReachable (e, this.mookModel.rangedRange)
    });
  ...
}

// target_ is a FVTT Token object
isTargetReachable (target_, attackRange_)
{
  return this.pathManager.path (target_.id).terminalDistanceToDest <= attackRange_;
}
...
}
```