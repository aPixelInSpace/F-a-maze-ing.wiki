A grid holds the connections between the cells and their configuration.

- [g-ortho](#g-ortho)
- [g-hex](#g-hex)
- [g-tri](#g-tri)
- [g-octas](#g-octas)
- [g-pentac](#g-pentac)
- [g-brick](#g-brick)
- [g-polar](#g-polar)

## g-ortho

Classic grid where every cell has four neighbors (except on the edge)

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-hex

Hexagonal grid where every cell has six neighbors (except on the edge)

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-tri

Triangular grid where every cell has three neighbors (except on the edge)

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-octas

Octagonal and square grid where every cell has eight or four neighbors (except on the edge)

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-pentac

Pentagon 'Cairo' grid where every cell has five neighbors (except on the edge)

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-brick

Brick grid where every cell has six neighbors (except on the edge). Same as the hexagonal grid but the connections between the cells is different.

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```

## g-polar

Polar grid where every cell has a number of neighbors that expand toward the edge.

```
  -e, --empty    (Default: false) If true, the grid will have no internal connections

  -s, --seed     RNG seed, if none is provided a random one is chosen

  -w, --weave    (Default: 0) Value between 0.0 and 1.0 to generate 'bridges' / weave the maze
```