# Cosmology

Interactive models of expanding universes. Served at
`erikson1970.github.io/projects/cosmology/`.

## Contents

```text
index.html            section page
expanding-sphere/     Expanding Sphere Redshift Lab v1.0
  index.html          the simulator
  SPEC.md             the specification it was built from
```

`expanding-sphere/index.html` is one self-contained file (Google Fonts is the
only external load). Six galaxies sit on the surface of an expanding sphere. The
page shows, for galaxy C and one outer galaxy side by side:

- relative velocity now, split into expansion and motion
- redshift of the light arriving now, split the same way
- the sky now, the sky over time, and the edge of the observable universe

There are four expansion laws: coasting, decelerating, accelerating and
recollapsing. The law is prescribed, galaxies do not attract each other, and mass
sets brightness only. Gravity is recorded in `SPEC.md` section 14 as a possible
version 2.

## Tests

Open `expanding-sphere/?test=1` to run the physics checks from `SPEC.md`
section 12. The physics lives in its own script block (`Phys`), separate from the
drawing code.
