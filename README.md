# Geodesics in Heat

CS450 term project. We implement the heat method from "Geodesics in Heat" (Crane, Weischedel, Wardetzky 2013) in the learnply2 code from the homework.

## Build

```
mkdir build
cd build
cmake ..
make
```

Eigen is in the eigen folder so you don't need to install it.

## Run

```
./learnply2 ../models/bunny.ply
./learnply2 --t 8 ../models/happy.ply
```

--t sets m in t = m*h^2. The default is 1. Some meshes with many obtuse triangles, like happy.ply, need a larger m.

Hold Alt and click a vertex to set the source. Alt+Shift+click adds another source. Key 5 shows the heat method distance and key 6 shows the Dijkstra distance. [ and ] change m. Keys 1-4 change the display mode like in the homework.
