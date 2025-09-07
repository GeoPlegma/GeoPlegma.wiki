## Attendees

* @joaocsmanuel
* @danlooo
* @d-consoli
* @MichaelJendryke
* @ldeousa

## Roadmap to v0.1

A roadmap to a first official release was settled upon. A consensus emerged on having at least one functioning DGGRS implemented internally. This way a template for further development is established. The essential components for this release are:
- A **map projection**. The `gp-proj` member crate already implements the Slice & Dice projection, just needs testing and validation. The remaining crates may at this stage assume it is functioning properly. @sunayana and @joaocsmanuel will continue the work on this crate (eventually with help from @jjimenez).

- A **icosahedron tesselation**. @ldesousa and @MichaelJendryke are keen on developing an hexagonal tesselation with aperture seven and starting from twelve pentagons at level 0 (as implemented in DGGRID). To decide whether to use baricentric coordinates or go with a simple trigonometric approach. @danloo and @d-consoli may in parallel develop a diamond based tesselation, mirroring the work in DGGS.jl.

- An **index**. This will be Z7 for hexagons and the DGGS.jl approach for the diamonds (also developed in parallel). 

![GeoPlegma roadmap sketch](https://media.licdn.com/dms/image/v2/D4D22AQHe-cVZ68LcTw/feedshare-shrink_2048_1536/B4DZklaR8AJYAw-/0/1757269271387?e=1759968000&v=beta&t=KadWdLV8GCQgbs4A8qavZ6WKY5REXmm_N4ChhUCrbpM)

## Project restructure

A new structure was devised, primarily making crate and trait names more expressive. The relevant member crates now are:

- **`api`** (previously `dggrs`): contains the user faced API and the adapters to external libraries (DGGRID, DGGAL, etc). `Dggrs:Port` was also renamed to `DggrsApi`. 

- **`gp-proj`**: functionalities to map the spherical surface into polyhedra faces. Transforms latitude-longitude pairs into Cartesian coordinates and the inverse. May in the near future also provide baricentric coordinates relative to the concerned polyhedron face. To decide on the identification of the concerned polyhedron face. 

- **`gp-dggrs`**: internal implementations of DGGRS. All methods to tessellate polyhedron faces and apply zones indexes reside in this member crate. This crate will expose/comply to its own API, meant for internal project use.

## JavaScript bindings

JavaScript bindings are fully functional. At the moment, it's only providing DGGRID, but as time goes on and as more development keeps growing in GeoPlegma, more things will be added to it. It works strictly on server side frontends, not on client-side, eventually client-side support will be added for the new grid implementations (DGGRID will not have client-side support). The other third-party library included in GeoPlegma already provide JavaScript bindings or have underlying issues.

## DGGRS registry

Work started on a [DGGRS registry](https://github.com/GeoPlegma/dggrs-registry) expressed in RDF. A draft web ontology was encoded, as also a few DGGRS examples. This registry will in the near future provide unique URIs identifying DGGRS and their implementation through the W3ID project. These can then be applied in the [API Factory](https://github.com/GeoPlegma/GeoPlegma/blob/master/api/src/factory.rs).

## Acknowledgement

The GeoPlegma project thanks the [OpenGeoHub Foundation](https://opengeohub.org/) and their staff for hosting this code sprint.