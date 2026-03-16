# Markov Chain Visualiser

An interactive single-file HTML application for building, simulating, and analysing discrete-time Markov chains.

### [Launch App](https://brendanjameslynskey.github.io/Markov_Chain_Visualisation/)

---

## Features

### State Diagram Editor
- Click on the canvas to add states (circles)
- Drag between states to create transitions (switch to edge mode)
- Double-click edges to set transition probabilities
- Double-click states to rename them
- Drag states to reposition them
- Delete tool removes states or edges
- Auto-layout arranges states in a circle
- Transition matrix is editable directly in the side panel
- Row sum validation ensures each row sums to 1

### Preset Examples
- **Weather Model** -- 3-state chain (Sunny, Cloudy, Rainy)
- **Gambler's Ruin** -- 5-state absorbing chain
- **PageRank Mini-Web** -- 4-page web graph
- **Random Walk on Graph** -- 5-node cycle
- **Ehrenfest Model** -- 5-state diffusion model

### Simulation
- Animate tokens moving between states according to transition probabilities
- Adjustable speed (slow step-by-step to fast continuous)
- Multiple simultaneous walkers (1--20)
- Real-time visit frequency histogram
- Comparison of empirical frequencies against theoretical stationary distribution

### Stationary Distribution
- Computes the stationary distribution pi via power iteration on P^T
- Displays P^n for adjustable n, showing row convergence to pi
- Bar chart comparison of empirical vs theoretical distributions
- Convergence diagnostics

### Classification
- Classifies each state as transient, recurrent, or absorbing
- Identifies communicating classes
- Checks irreducibility, aperiodicity, and ergodicity
- Computes absorption probabilities for absorbing chains
- Computes expected number of steps to absorption
- Displays expected hitting times between all state pairs

### Matrix View
- Full transition matrix P displayed as a colour-coded grid
- P^n for adjustable n
- Eigenvalue computation (QR algorithm)
- Highlights dominant eigenvalue (= 1) and second eigenvalue (mixing rate)
- Spectral gap and approximate mixing time

### Controls

| Tool | Action |
|------|--------|
| **+ Add State** | Click canvas to place a new state |
| **Arrow Add Edge** | Click source state, then target state |
| **X Delete** | Click a state or edge to remove it |
| **Clear All** | Remove everything |
| **Auto Layout** | Arrange states in a circle |

### Tabs

1. **Diagram** -- Build and edit the chain
2. **Simulation** -- Run random walks and observe convergence
3. **Stationary Distribution** -- Analyse the equilibrium
4. **Classification** -- State types, communicating classes, absorption
5. **Matrix View** -- Eigenvalues, matrix powers, spectral analysis

## Technical Details

- Pure vanilla JavaScript, HTML5 Canvas -- no external dependencies
- Eigenvalues computed via Hessenberg reduction + QR iteration with Wilkinson shifts
- Stationary distribution via power iteration
- Absorption probabilities via fundamental matrix N = (I - Q)^{-1}
- All computation runs client-side in the browser

## Visual Style

Dark theme matching the Eigenvalue Explorer aesthetic:
- Background: `#0f0f13`
- Surface: `#1a1a24`
- Accent colours: teal (`#2dd4bf`), amber (`#fbbf24`), rose (`#fb7185`)
- Fonts: DM Sans (UI), JetBrains Mono (numerical data)
