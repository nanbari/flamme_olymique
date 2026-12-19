# Olympic Flame Itinerary (C)

**University data-structures project in C**: modelling the Olympic flame relay as an itinerary through regions, implemented **twice, with a linked list and with an array**, to compare the two data structures.

## What it does

- Models **regions** (name, coordinates, main town, number of inhabitants) and an **itinerary** as an ordered sequence of regions
- Two implementations of the same interface (`itineraireflamme.h`):
  - `itineraireflamme_liste.c`: **singly linked list** (add and remove stages at the end, traversal)
  - `itineraireflamme_tableau.c`: **array**
- Queries on an itinerary, such as the total number of inhabitants along the route
- Every function documented with **preconditions and postconditions**
- **Unit tests** for both implementations with the seatest framework (`*_test.c`)

## Tech stack

C · Makefile · seatest (unit testing)

## Build and test

```bash
make          # builds itineraireflamme_liste and itineraireflamme_tableau
```

---

**Nabila Anbari** · [LinkedIn](https://www.linkedin.com/in/nabila-anbari-dev) · [GitHub](https://github.com/nanbari)
