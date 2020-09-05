# Examples
## Macro usage
https://imgur.com/a/lSaMERN
```
// We are going to find a path between the currently selected token
// and all other tokens on the canvas. Then, we are going to find
// the closest token and move next to it, avoiding collisions.

// Some functions are asynchornous, so this code needs to be wrapped
// in a (async () => { ... }) (); block
(async () => {

const self = token;

// The PathManager and PointFactory are located at:
// game.FindThePath.X.PathManager
// game.FindThePath.X.PointFactory
// where X is either Manhattan or Chebyshev, depending on if the system allows diagonal movement (Chebyshev) or not (Manhattan)
// You can also use Euclidean which defaults to Manhattan for finding neighbors
const pm = game.FindThePath.Manhattan.PathManager;
// Don't put a path in the global manager that you don't mind being cleared
pm.clearAll ();
const pf = game.FindThePath.Manhattan.PointFactory;

for (let t of canvas.tokens.placeables)
{
  if (t.id === self.id)
    continue;

  // 6 is, in this case, the maximum number of moves the token can make
  await pm.addToken (self, t, 6);
}

let min = Infinity;
let path = {};

pm.paths (self.id).forEach ((v, k) => {
  if (v.valid && v.cost < min)
  {
    min = v.cost;
    path = v;
  }
});

// The final node in the path is on top of the token, so we want all
// points up to 1 unit away
for (let point of path.within (1))
{
  // Note: FVTT expects token updates with pixel units
  await self.update ({ x: point.px, y: point.py }).catch (err => {
    ui.notifications.warn (err);
  });

  // Tokens with size == 1 can use use:
  // await canvas.animatePan ({ x: point.cpx, y: point.cpy });
  // Otherwise, we can use the point factory to find the center
  // Although, since we are using pixel coordinates here, self.center should work too, but that wouldn't be instructive :)
  const center = pf.centerFromToken (self);
  await canvas.animatePan ({ x: center.px, y: center.py });
  // Stall the movement a little bit to make it easy to follow
  await new Promise (resolve => setTimeout (resolve, 250));
}

}) ();
```
## Module usage
A 2x2 token of width and height 100 px is on the canvas. The grid size is 50 px. Its top-left corner is located at (600, 800). To find between it and the mouse cursor (1200, 1800), you could do something like:

```
const token = canvas.tokens.get (id);
const pf = game.FindThePath.Manhattan.PointFactory;
const movementRange = Infinity;
const path = await PathManager.pathToPoint (pf.fromToken (token), pf.fromPixel (1200, 1800), movementRange);
```

If you're looking for a path to a region, you can find that with:

```
const token = canvas.tokens.get (id);
const pf = new PointFactory(MinkowskiParameter.Euclidean);
// Top left corner of a tile. You may need to do some handling to snap the mouse corner to the correct corner.
const mouse = canvas.app.renderer.plugins.interaction.mouse;
const local = mouse.getLocalPosition(canvas.app.stage);
const regionOrigin = pf.fromPixel(local.x, local.y);
const regionWidth = 1;
const regionHeight = 5;
const movementRange = 10;
const path = await PathManager.pathFromData ({
  "origin": pf.fromToken (token),
  "dest": pf.fromPixel (regionOrigin.x, regionOrigin.y, regionWidth, regionHeight),
  "token": token, // Gets the width and height of the token that is being moved
  "movement": maxDist
});
console.log (path.path);
```
Either of these will return a collision-free path from start to end, if it exists. If a path does not exist, it will still return a path. The "path.valid" flag indicates whether a path was found.

I am currently using this path planner in a combat automation module I am developing. Here are some code snippets on how it is achieved.

```
import { PathManager, isTraversable } from "/modules/lib-find-the-path/scripts/pathManager.js";
import { PointFactory, Neighbors, AngleTypes } from "/modules/lib-find-the-path/scripts/point.js";

export class Mook
{
constructor (token_, metric_)
{
  ...
  this._pointFactory = new PointFactory (metric_);
  this._pathManager = new PathManager (metric_);
}

async sense ()
{
  this.pathManager.clear (this.token.id);
  ...
  for (let target of this.visibleTargets)
    await this.pathManager.addToken (this.token, target, this.movementRange);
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
  this.pathManager.path (this.token.id, target.id).within (target.range).forEach (p => {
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
  return this.pathManager.path (this.token.id, target_.id).terminalDistanceToDest <= attackRange_;
}
...
}
```