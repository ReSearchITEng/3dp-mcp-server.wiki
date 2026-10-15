Welcome to the 3dp-mcp-server wiki!
Improvements
# Phase1
Context: 3dp-mcp-server CAD Capability Layer & AI Agent Workflow
What 3dp-mcp-server Is:
3dp-mcp-server is a Model Context Protocol (MCP) server and Python tool suite designed specifically for generative 3D printing and CAD modeling using build123d. It bridges AI agents (Jules, Gemini, Claude, Cursor, etc.) and programmatic 3D CAD modeling by providing tools for geometry creation, boolean operations, mechanical parts (threads, fasteners, gears, hinges, enclosures, snap-fits, dovetails via bd_warehouse), printability analysis (overhangs, bridges, orientation), and multi-format exports.

How We Use It in an Autonomous CAD Agent Workflow:
Natural Language Request to Parametric Code:

The user describes a physical mechanical object (e.g., from a mobile phone or web client).
The AI agent reads parameter and workflow guidelines (AGENTS.md) and generates clean, modular, named-parameter build123d Python code inside models/<model_name>/model.py and parameters.py.
Autonomous Iteration & Verification Loop:

The agent executes model.py and uses 3dp-mcp-server tools to: a. Verify geometric validity and measure bounding dimensions. b. Run analyze_printability against target printer profiles (checking build volume limits, overhang angles, wall thickness, and bridge spans). c. Execute suggest_orientation for optimal bed contact and minimal support usage. d. Generate 4-angle orthographic & isometric renders (renders/*.png) to inspect visual geometry.
Multi-Format Deliverables & Mobile Visualization:

Once validated, 3dp-mcp-server exports production-ready deliverables:
STEP for CAD CAD editing / slicer CAD import
STL / 3MF for 3D slicing (Bambu Studio / PrusaSlicer)
GLB for touch-friendly WebGL viewing on GitHub Pages (index.html)
Agreed Changes to be Made to 3dp-mcp-server (ReSearchITEng/3dp-mcp-server Fork & PR to brs077):
Enhanced export_model Tool (src/threedp_mcp/tools/core.py):

glb Export Support: Native support for exporting models directly to .glb format using trimesh mesh conversion so web/mobile 3D viewers can load models without external file conversion steps.
Robust 3mf Fallback Export: Fallback STL-to-3MF mesh conversion handling using trimesh to prevent failures on environments missing native C-bindings.
Printer Profile-Aware analyze_printability (src/threedp_mcp/tools/analysis.py):

Accept printer model parameters (build volume, max overhang angle, min wall thickness, layer height) dynamically via configuration or parameter overrides, supporting Bambu Lab printers (x1c, p1s, p1p, a1, a1_mini, x1e, x2d) and generic FDM printers instead of hardcoded printer bounds.
Multi-Agent Guidelines (AGENTS.md):

Introduce agent-agnostic guidance (AGENTS.md) in the repository root detailing skill discovery (skills/), tool selection (design-model, modify-model, parametric-components, mechanical-parts, print-prep), parameter definitions, and non-interactive CLI/Python invocation patterns.
GLB / Rendering Utility Module (src/threedp_mcp/tools/utility.py & analysis.py):

Expose helper functions for generating orthographic/isometric PNG previews and updating model manifests for web visualizers.