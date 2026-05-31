`library/animations.xml` references textures defined in `library/textures.xml`

## Tag Reference


### \<animations>
The parent tag

#### child elements

* \<ba>

### \<ba>

#### attributes

* f — frames
* id
* ks — key frames
* n

#### child elements

* \<bones>
* \<items>

### \<bones>

#### child elements

* \<b>

### \<b>

#### attributes

* id

#### child elements

* \<pos>

### \<pos>

#### attributes

* f — frame
* x — x position
* y — y position
* sx — scale x
* sy — scale y
* r — rotation
* col — color mask

### \<items>

#### child elements

* \<assetPos>

### \<assetPos>

#### attributes

* vf — visible frames
string of a frame visibility map in the form of `<frame-number>:<visibility>[,<frame-number:visibility>...]`
where visibility is 0 is not visible and 1 is visible. Omitted frame numbers take the last defined frame visibility.
* bi — bone id
* x — shift in x position
* y — shift in y position
* sx — scaled x
* sy — scale y
* r — rotation e.g 90
* filename