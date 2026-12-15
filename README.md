# Algorithmics (MTAT.03.238) Project - Comparison of AI Expansion Algorithms in a Hexagonal Strategy Game

Author: Andrei Potrebin

## AI behavior by strategy - demonstrations - seed 1000

Strategy 1: Naive

<img width="960" height="872" alt="expansion_1000_naive" src="https://github.com/user-attachments/assets/17d0585e-19a2-4922-9ee6-d0baae3c36c5" />

Strategy 2: Previous strategy + avoid sailing in lakes

<img width="960" height="872" alt="expansion_1000_no_lakes" src="https://github.com/user-attachments/assets/78e707fb-3825-45c8-8df0-c8144eb700b9" />

Strategy 3: Greedy

<img width="960" height="872" alt="expansion_1000_greedy" src="https://github.com/user-attachments/assets/081dd6c3-2b39-4de6-bc05-58c7cc1f5c94" />

Strategy 4: Previous strategy + A* for navigation

<img width="960" height="872" alt="expansion_1000_Astar" src="https://github.com/user-attachments/assets/130cc34e-f175-4e7a-a050-8216cdd11dc5" />

Strategy 5: Beam search

<img width="960" height="872" alt="expansion_1000_beam_search" src="https://github.com/user-attachments/assets/512ee560-e7aa-4487-819a-782687bb7f33" />


## Algorithms and implementation

The game uses a hexagonal grid represented as a graph, where each hex has up to six neighbors. The five AI strategies share the same game rules and build on the preceding strategies by introducing different algorithms for movement, exploration, or decision-making.

### Procedural map generation

Maps are generated using FastNoiseLite with fractal noise. Each hex is classified as land or water according to a noise threshold, producing different island layouts for each map seed.

```python
noise = FastNoiseLite(seed=map_seed)
noise.noise_type = NoiseType.NoiseType_OpenSimplex2S
noise.frequency = 0.012
noise.fractal_type = FractalType.FractalType_FBm
noise.fractal_octaves = 5

noise_value = noise.get_noise(new_hex_x*sample_scale, new_hex_y*sample_scale)
new_hex_type = 'land' if noise_value > 0.21 else 'water'
```

### Depth-First Search (DFS) – Island detection

DFS explores connected land hexes to identify individual islands. The algorithm uses a stack: the most recently discovered hex is explored first, and the search continues until the entire island has been found.

```python
def find_entire_island(hex_id):
    result = [all_hexes[hex_id]]
    to_check = [all_hexes[hex_id]]

    while to_check:
        current = to_check.pop()
        neighbors = get_land_hex_neighbors(current.id)

        for n in neighbors:
            if n not in result:
                to_check.append(n)
                result.append(n)

    return result
```

The resulting list is used to assign an island ID and calculate its size.

### DFS – Lake avoidance

The same algorithm is applied to connected water regions. While exploring each region, the AI records which islands border it. A water region bordering no more than one island is treated as a lake, since sailing through it cannot lead to another island.

Excerpt from `calculate_lake_hexes()`:

```python
while to_check:
    current = to_check.pop()
    water_body.append(current)

    for n in get_hex_neighbors(current.id):
        if n.hex_type == 'water' and n not in visited:
            to_check.append(n)
            visited.add(n)
        elif n.hex_type == 'land':
            neighboring_islands.add(n.island_id)

if len(neighboring_islands) <= 1:
    lake_hexes.update(water_body)
```

Strategy 2 avoids constructing boats in these regions.

### Randomized decisions – Naive strategy

The baseline strategy chooses randomly between suitable actions. When capturing land, it prioritizes coastal locations but selects randomly among the available candidates.

Excerpt from `ai_moves_its_settlers_on_land()`:

```python
unoccupied = [h for h in get_reachable_land_hexes(s.id) if h.possession == 'none']
coastal = [h for h in unoccupied if has_water_nearby(h.id)]

if coastal:
    ai_moves_settler(s.id, ai_rng.choice(coastal).id)
elif unoccupied:
    ai_moves_settler(s.id, ai_rng.choice(unoccupied).id)
```

This strategy provides the baseline for measuring the improvements introduced by the other algorithms.

### Breadth-First Search (BFS) – Movement and repositioning

BFS explores neighboring hexes in order of increasing distance. The simulator uses breadth-first exploration to determine movement destinations, while Strategy 3 uses BFS to calculate distances through owned territory toward unoccupied land or useful coastlines.

Excerpt from `get_distances_to_unoccupied_land()`:

```python
next_hex_idx = 0

while next_hex_idx < len(to_check):
    current = to_check[next_hex_idx]
    next_hex_idx += 1

    for n in get_hex_neighbors(current.id):
        if n.hex_type == 'land' and n.possession == ai_color:
            if n not in distances:
                distances[n] = distances[current] + 1
                to_check.append(n)
```

The queue initially contains owned hexes bordering expansion opportunities, each with a distance of zero. The calculated distances help settlers move toward these locations when they cannot immediately capture new land.

### Greedy algorithm – Evaluating possible moves

The greedy strategy assigns scores to possible land captures and house locations, then selects the highest-scoring option. Land scores favor nearby unoccupied territory and useful coastlines while discouraging overcrowding by settlers.

```python
def greedy_land_score(hex):
    neighbors = get_hex_neighbors(hex.id)

    unoccupied_neighbors = sum(1 for n in neighbors if n.hex_type == 'land' and n.possession == 'none')
    nearby_settlers = sum(1 for n in neighbors if n.obj == 'settler' and n.obj_color == ai_color)
    is_useful_coast = any(n.hex_type == 'water' and n not in lake_hexes for n in neighbors)

    return 4*unoccupied_neighbors - 2*nearby_settlers + 20*int(is_useful_coast)
```

The AI uses these scores to make locally preferable decisions without simulating their longer-term consequences.

### A* pathfinding – Navigation between islands

A* searches for shortest water routes using a priority queue. Each candidate is prioritized by the distance already traveled plus an estimate of the remaining distance to the destination.

Excerpt from `find_water_route_astar()`:

```python
for n in get_hex_neighbors(current.id):
    if n.hex_type == 'water' and n not in checked:
        distance = water_distances[current] + 1

        if distance < water_distances.get(n, float('inf')):
            water_distances[n] = distance
            previous_water_hex[n] = current

            distance_left = min(get_hex_distance(n, w) for w in destination_water)
            heapq.heappush(to_check, (distance+distance_left, n.id, n))
```

The algorithm reconstructs the route using the recorded previous hexes. The AI then compares possible destination islands using their unoccupied area divided by estimated sailing time plus one, prioritizing destinations that offer more territory for the travel required.

### Beam Search – Planning future decisions

Beam Search explores several possible future decisions without keeping every possible sequence. At each search depth, it evaluates the resulting game states and retains only the best candidates for further exploration.

Strategy 5 considers four spending policies: `normal`, `save`, `recruit`, and `boat`. It uses a beam width of 2 and a search depth of 2 turns.

Excerpt from `ai_expansion_beam()`:

```python
for decision in ['normal', 'save', 'recruit', 'boat']:
    ai_loads_simulation_state(future_state)

    if future_turn > 0:
        ai_records_its_statistics()

    ai_beam_turn(decision)
    end_turn()
    update_ai_stats()
    whichth_turn += 1

    sailors = sum(1 for h in all_hexes if h.hex_type == 'boat' and h.obj == 'settler' and h.obj_color == ai_color)

    score = ai_stats['area']
    if whichth_turn <= 20:
        score += sailors

    if future_turn == 0:
        chosen_decision = decision
    else:
        chosen_decision = first_decision

    possible_games.append((score, money, chosen_decision, ai_saves_simulation_state()))
```

After evaluating the candidates, they are sorted by score, with remaining money used to break ties. Only the two highest-ranked states are retained:

```python
possible_games.sort(key=lambda game: (game[0], game[1]), reverse=True)
future_games = possible_games[:beam_width]
```

The AI restores the original game state and executes the first decision of the best predicted sequence. The search is repeated on the following turn.

This approach requires considerably more computation than the other strategies because each decision involves simulating additional turns.

### Experimental setup

All five strategies were evaluated on the same 500 maps, using seeds from 1 000 to 1 998 with a step of 2. Each simulation lasted 20 turns. The map seed, starting-position seed, and AI random seed were kept identical between strategies.

**Parallel execution.** The experiment used `joblib` with 10 worker processes to run independent maps simultaneously. Each worker maintained its own simulation state. Execution time was measured with `perf_counter()` inside each simulation, so the reported average times reflect execution under parallel CPU load.

**Handling ties.** The raw win counts credit every strategy tied for the highest area. For the winning-percentage pie chart, tied wins were divided equally: if two strategies tied, each received half a win. This ensures that the percentages sum to 100%.
