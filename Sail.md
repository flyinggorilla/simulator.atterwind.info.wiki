Sails follow approximately a parabolic shape with it's max depth moved forward from the middle of the sail. Moving the camber or draft position forward from the 50% middle position, produces a better lift and comes close to a shape of a airwing. In practice camber position is moved forward towards a 36-45% position relative to chord length. In real world, the ways to move the camber position forward are:
* Asymmetrical shaped battens (one end is thicker then the others). Such battens are made to bend under longitudinal pressure already at positions of choice, so have their max bend-depth typically somewhere between 36% to 45% of length. [Fiberfoam battens](https://www.fiberfoam.net/products/technical-tips/) are designed and made with their position of maximum camber at between 38% and 45%. Similarily also [Dynaflex battens](https://dynaflexsailbattens.com/technology/).
* Pulling the cunningham bends the mast, flattens the sail, and moves the camber position forward. This changes also entry and exit angle of the sail shape. (cunningham is right now experimental in the simulator and I am not happy yet with the produced sail shape, but it provides already an idea)
* Mast rotation influences the shape. Popular [Fiberfoam tapered A-Class masts](https://www.catsailingnews.com/2015/02/a-class-dna-mast-now-built-by-fiberfoa.html) have a shape of 160×60 mm in the bottom to 130×45 mm in the top.
* For sure there is more, e.g. the how the sail is cut/made may influence the camber position too. 

[<img src="https://github.com/flyinggorilla/simulator.atterwind.info/blob/master/screenshots/parabolicsailshape.jpg" width=50%>](https://simulator.atterwind.info/?bh=135&bs=22&ws=15&wh=0.27&ch=5.8&cs=0.7&cl=1.2&cry=9.7&crz=15.4&crx=-58.6&cth=0.3&cts=-2.7&ctl=0.1&csh=1)

The simulation calculates the sail-shape in two steps. First it is modeling a flat 2D version of a sail, with dimensions listed below in the table, and evently distributed mesh points. Then the sail shape is calculated based on Lester Gilbert's great summary of calculating a parabolic sail shape design and the surrounding theory, which is provided on [onemetre.net][onemetre]. This parabolic shape is transformed into rotations, which are applied to all the mesh-points or vortices of the sail, turning the 2D sail into a 3D shaped sail. This approach simplifies modeling sail twist, by calculating apparent wind at each level of the sail and adding this rotation change to the rotation already determined for the sail shape. Limiting the max rotation difference between nearby levels of the sail lets, e.g. max 1° rotation difference between sail height of 1000mm vs. 1010mm is a simple approximation to limit stretching of the virtual sail material.

|metric|value|comment|
|---:|:---|:---|
|camber position|45%|Camber or draft is slightly forward from middle|
|camber depth|10%|this is % of chord length|
|chord at tack|2125mm|this is tack distance from mast of a powered sail. approximately the boom length minus outhaul length from boom tip|
|chord at mast top|390mm|the sail shape at the mast top is simply a scaled down version of the shape at the tack level|
|tack height|900mm|tack position above deck|
|mast and sail height|9065mm||
|mast width|140mm|the mast is treated as part of the parabolic sail shape and follows its shape and entry angle|
|decksweeper width|900mm|decksweeper area is treated differently, it follows the sail shape of the tack height and gets clipped off|
|leech curvature|200mm|A-Cat sails are open in design, only limited to 13.94m² in area including the mast. This curvature has been picked arbitrary to visually look closer to the real-world sails.|
|sail area|13.94m²|The simulator calculates the area of the parabolic shaped sail by summing up the area of the triangular faces.|
|girth at tack|2181mm|Girth is calculated numerically summing up the distance of 1000 points that are modeled along the parabolic shape, after scaling it to match the chord length|
|angle of attack|20°|Apparent wind direction vs. sail chord, this drives the sail twist math (15°-20° are good angles)|
|foiling height|52cm|Moves the entire sail to a 52cm higher position|

Note, when boat is foiling, what happens at 13kts+, then the boat lifts by 52cm, thus sail is higher above water what has a slight impact on twist in lower sail area. 

![Apparent wind and sail angles](https://github.com/flyinggorilla/simulator.atterwind.info/blob/master/sailanglesdiagram.jpg)
