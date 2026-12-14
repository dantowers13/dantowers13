### Dan Towers

Engineering manager at [Blaize](https://www.blaize.com), based in Leeds. I run
the teams behind our AI runtime, AI model development and customer solution
validation, and I've delivered edge-AI video analytics deployments on site
across the US, Asia, the Middle East and North Africa.

I manage, but I still write code. At Blaize I built the Python AI runtime from
scratch (Cython bindings over a C++ OpenVX core), wrote a custom LLDB-based
debugger for the Blaize GSP, and led the Picasso video analytics framework. My
work code isn't public, so this page is the code I write at evenings and
weekends.

**Mostly:** Python · C++ · Rust · embedded (ESP32, Raspberry Pi) · machine vision

---

#### Featured

**[Colonies & Companies](https://github.com/dantowers13/colonies_and_companies)** (Rust, Godot 4)<br>
A grand strategy simulation of 1680–1820. It's a headless Rust engine
that runs 140-year campaigns deterministically, with a Godot client on top
via GDExtension. Trade flows, commodity cycles, colonial revolts and coalition wars
come out of the simulation rather than being scripted. The world map is a measured
8192×4096 province raster built from Natural Earth. 138 tests, several of which
assert history ("Iceland has no land neighbours").

**[ETW Region Compiler](https://github.com/dantowers13/etw-region-compiler)** (Python, reverse engineering)<br>
Adds new regions and factions to *Empire: Total War* by reverse-engineering
its undocumented binary campaign files and regenerating the derived structures
that must stay consistent across them: pathfinding grids, mesh, quadtree, AI
region graph. The [lab notebook](https://github.com/dantowers13/etw-region-compiler/blob/dev/docs/reverse_eng/deep_dive.md)
logs every crash along with its root cause.

---

#### How I build

I use Claude Code as the implementation tool on my side projects, and the commit
history shows it. I own the architecture, the constraints and the review. Each
repo's `CLAUDE.md` is where that lives: the power budget for a battery e-paper
display, the rule that a simulation engine never opens an image file, why a
derived file must never be hand-edited. Writing those down precisely is the part
of engineering I think matters most now.
