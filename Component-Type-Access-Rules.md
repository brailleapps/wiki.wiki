Every component type has its own access rules. The access rules are implicitly defined in [[Project Types|Types]]. Here we'll list them explicitly.

- Application components can access
  - Consumer, API and Library components
- Consumer components can access
  - API and Library components
- API components
  - can access the SPI service discovery mechanism
  - are accessed by OSGi service discovery mechanism
- Provider components can access
  - API and Library components
- Library components can not access any component types

![https://docs.google.com/drawings/d/e/2PACX-1vRqox-G4_ae4lVTUke8F19HpI898VMUweozhYDPLfSypc5UxPzWwe_1LMDsZcZnNtA_IOY-t2gx8WD-/pub?w=535&h=336&dummy=.jpg](https://docs.google.com/drawings/d/e/2PACX-1vRqox-G4_ae4lVTUke8F19HpI898VMUweozhYDPLfSypc5UxPzWwe_1LMDsZcZnNtA_IOY-t2gx8WD-/pub?w=535&h=336&dummy=.jpg)

Figure: Summary of component type access rules.