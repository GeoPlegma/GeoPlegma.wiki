## Attendees

* @joaocsmanuel
* @danlooo
* @d-consoli
* @MichaelJendryke
* @ldeousa

## Roadmap to v0.1

A roadmap to a first official release was settled upon. A consensus emerged on having at least one functioning DGGRS implemented internally. This way a template for further development is established. The essential components for this release are:
- A *map projection*. The `gp-proj` member crate already implements the Slice & Dice projection, just needs testing and validation. The remaining crates may at this stage assume it is functioning properly. @sunayana and @joaocsmanuel will continue the work on this crate (eventually with help from @jjimenez).
- A *icosahedron tesselation*. @ldesousa and @MichaelJendryke are keen on developing an hexagonal tesselation with aperture seven and starting from ten pentagons at level 0 (as implemented in DGGRID). To decide whether to use baricentric coordinates or go with a simple trigonometric approach. @danloo and @d-consoli may in parallel develop a diamond based tesselation, mirroring the work in DGGS.jl.
- An *index*. This will be Z7 for hexagons and the DGGS.jl approach for the diamonds (also developed in parallel). 

## Project restructure

A new structure was devised, primarily making crate and trait names more expressive. The relevant member crates now are:

- *`api`* (previously `dggrs`): `Dggrs:Port` renamed to `DggrsApi`. 

- *`gp-proj`*:

- *`gp-dggrs`*: 

## JavaScript bindings

## DGGRS registry