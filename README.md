# Warehouse Order Picking Optimization (Batching + Routing)

A C program demonstrating warehouse order batching and nearest-neighbor routing using foundational C concepts: 1D/2D/3D arrays, functions, pointers, dynamic memory (`malloc`/`free`), input validation, and bubble sort.

## Features
- **3x3 Warehouse Grid:** Products mapped by aisle (row `0–2`) and shelf (column `0–2`) with stock, unit weight, and unit volume.
- **Interactive Order Entry:** Validates order counts, product IDs (`00`–`22`), duplicate items, stock limits, and numeric inputs.
- **Capacity Constraints:** Three picker carts (`Picker 1`, `Picker 2`, `Picker 3`) with weight, volume, and item limits.
- **Order Batching:** Sorts orders heaviest-first and groups compatible orders into batches.
- **Nearest-Neighbor Routing:** Calculates Manhattan distance from the depot (`(-1, 0)`), across needed shelves, and back.
- **Comparison Report:** Compares total walking distance, estimated walk time (`10` steps/min), and distance saved between single-order picking and batched picking.

## Compile and Run

```bash
gcc -Wall -Wextra warehouse_picking.c -o warehouse_picking
./warehouse_picking