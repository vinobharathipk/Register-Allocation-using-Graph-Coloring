
# Register Allocation using Graph Coloring

class InterferenceGraph:
    def __init__(self):
        self.graph = {}

    def add_node(self, var):
        if var not in self.graph:
            self.graph[var] = set()

    def add_edge(self, u, v):
        if u != v:
            self.graph[u].add(v)
            self.graph[v].add(u)

    def get_nodes(self):
        return list(self.graph.keys())


def build_interference_graph(live_sets):
    """
    live_sets: list of sets, each representing variables alive at that instruction
    """
    g = InterferenceGraph()
    for live in live_sets:
        for var in live:
            g.add_node(var)
        for u in live:
            for v in live:
                if u != v:
                    g.add_edge(u, v)
    return g


def graph_coloring(graph, K):
    """
    Simple greedy coloring algorithm.
    K = number of available registers
    """
    nodes = sorted(graph.get_nodes(), key=lambda n: len(graph.graph[n]), reverse=True)
    color_assignment = {}
    colors = list(range(K))

    for node in nodes:
        neighbor_colors = {color_assignment[n] for n in graph.graph[node] if n in color_assignment}
        for color in colors:
            if color not in neighbor_colors:
                color_assignment[node] = color
                break
        else:
            color_assignment[node] = None  # spilled (no color available)
    return color_assignment


# Example Input (liveness sets)
live_sets = [
    {"a", "b"},
    {"b", "c"},
    {"a", "c", "d"},
    {"d", "e"}
]

# Build graph and color
graph = build_interference_graph(live_sets)
allocation = graph_coloring(graph, K=3)  # suppose we have 3 registers

print("Interference Graph:")
for node, neighbors in graph.graph.items():
    print(f"{node}: {neighbors}")

print("\nRegister Allocation:")
for var, reg in allocation.items():
    if reg is not None:
        print(f"{var} → R{reg}")
    else:
        print(f"{var} → SPILLED (no register available)")
