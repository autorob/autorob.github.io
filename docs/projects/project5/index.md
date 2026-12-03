# Project 5 — Motion Planning (extra credit)

## Overview

In Project 1 your runtime found paths with **A\* graph search** on a 2-D grid. A* is a good fit
when the space to search is small: a robot base moving in the plane has two degrees of freedom,
and a grid over them has a manageable number of cells. A robot arm is different. Every joint adds
a dimension to the robot's **configuration space** (C-space), and a grid with `k` cells per
dimension has `k^n` cells for `n` joints: ten cells per joint is 100 cells for a base, but
10,000,000,000 for a 7-joint arm with a planar base. This is the **curse of dimensionality**:
exhaustive search grows exponentially with the number of degrees of freedom, and quickly becomes
intractable.

Project 5 turns to **sampling-based planning**, which brings randomness into the search. Instead
of covering the whole space, a sampling-based planner grows a tree of collision-free
configurations toward random samples, and stops as soon as the tree connects the start to the
goal. It trades the completeness and optimality guarantees of exhaustive graph search for
planning that stays tractable in high-dimensional, cluttered spaces. The planner taught in
lecture, and the one this project asks for, is **RRT-Connect** (Kuffner and LaValle, ICRA 2000):
two Rapidly-exploring Random Trees, one grown from the start and one from the goal, that
repeatedly extend toward a random sample and then try to connect to each other.

A planner is only as good as its **collision detection**: it must be able to ask "is this
configuration safe?" thousands of times a second. As in lecture, you will test each link of the
robot against sphere obstacles with an **axis-aligned bounding box (AABB) against sphere** test:
the link's box, in the link's own frame, inflated by the sphere's radius, against the sphere's
centre carried into that frame.

Project 5 is an **extra-credit** project with **no checkpoint**. You will build two RRT-Connect
planners on top of your Project 1–4 runtime:

1. **`/plan_path_2d`**: RRT-Connect for a point in a 2-D world of circular obstacles. It needs no
   robot description.
2. **`/plan_motion`**: RRT-Connect in a robot's configuration space, every movable joint plus,
   optionally, the planar base, returning a dense trajectory in which every point is a valid
   configuration: within the joint limits, the base inside the world boundary, and every link
   clear of every sphere.

The second planner needs a collision checker for the robot, which you write yourself (see "State
validity"). It is graded through the paths `/plan_motion` returns, not as a service of its own.

Project 5 is **kinematics and search only**: no mass, inertia, gravity, simulation or control
gains, and no executing the plan on a robot.

**Dates.** Released Wed Dec 2, 2026. The project is due **Mon Dec 14, 2026**.

Everything speaks the same ROS-like protocol on the same `127.0.0.1:9095` TCP/JSON gateway as
Projects 1–4 ([the course rosbridge protocol](../project1/ROSBRIDGE_PROTOCOL.md)): newline-delimited
JSON over a plain TCP socket, not HTTP and not WebSocket. **Bring your own Project 1 middleware
and gateway and your Project 3 parameter server, URDF reader and forward kinematics.** The
starters do not include them.

**Write the planner and the collision test yourself.** Do not add an external motion-planning,
collision-detection, linear-algebra or URDF-model library; the course image has none anyway (no
OMPL, FCL, Eigen or numpy). The one piece of plumbing the course supplies is the same **XML
parser** as Projects 3 and 4. You may use Python, C, C++, or Rust, and internal process and
thread topology is your choice, as in the earlier projects.

The exact contract is [`spec/MOTION_API.md`](MOTION_API.md); the URDF rules, including
each link's collision shape, are [`spec/ROBOT_DESCRIPTION.md`](ROBOT_DESCRIPTION.md).
This handout explains the assignment and gives advice; it does not repeat every rule. **Where this
handout and the spec differ, the spec wins.** An input the spec marks UNSPECIFIED is one your
runtime will never be sent: you may do anything with it except crash or hang.

## Learning goals

- Understand why exhaustive search does not scale with the number of degrees of freedom, and how
  sampling-based planners avoid that.
- Implement **RRT-Connect**: random sampling, nearest-neighbour search, extending by a fixed step,
  connecting two trees, and extracting the path.
- Implement **collision detection** for a kinematic robot: forward kinematics for an arbitrary
  configuration, the inverse of each link's pose, and an AABB-against-sphere test; plus joint
  limits and a world boundary.
- Plan in a **configuration space** that mixes bounded joints, unbounded (circular) joints and a
  planar base, and return a path that is valid at every point a robot would be sent to.

## System architecture

```text
   external client ──call──► /plan_path_2d ──► your 2-D planning node
                                               (no robot description)

   external client ──set_param robot_description──► param_server
                                                         │ get_param
                                                         ▼
   external client ──call──► /plan_motion ──► your configuration-space planning node
                                              (URDF reader + FK from Project 3,
                                               your collision checker)
```

| Piece | Status |
|---|---|
| Gateway on `127.0.0.1:9095` and middleware | yours, from Project 1 |
| `param_server` (`/param_server/set_param`, `/param_server/get_param`) | yours, from Project 3, unchanged |
| URDF reader and forward kinematics | yours, from Project 3, extended to read each link's collision shape |
| `/plan_path_2d` | **new** |
| Collision checker (state validity) | **new**, used by your `/plan_motion` (in-process, or as an optional `/check_state_validity` service of your own) |
| `/plan_motion` | **new** |
| Project 3's `robot_state_publisher`, Project 4's IK services | optional: they may run, nothing in Project 5 uses them |

**Nothing in your `make run` may publish `/joint_states` or set `robot_description`.** Robots
arrive only from outside your runtime, through `/param_server/set_param`. If your Project 2 or 3
runtime included a `joint_state_publisher` or a simulator, leave it out of `make run`.

## How Project 5 builds on Projects 1–4

| Project | What Project 5 reuses |
|---|---|
| 1. A* | The gateway, the middleware and the TCP/JSON protocol, unchanged. A* was search on a grid; `/plan_path_2d` is the same kind of problem (a start, a goal, obstacles, a boundary) solved by sampling instead. |
| 2. Pendularm | Services between nodes, and keeping a node responsive while it computes. |
| 3. Forward kinematics | The parameter server, the URDF reader and forward kinematics: collision detection runs your FK for every configuration it tests. |
| 4. Inverse kinematics | The `robot_description` handling (`description_version`, picking up a reloaded robot within 2 s). An IK solution is often the *goal* you would hand to a motion planner; nothing in Project 5 calls IK. |

The output of `/plan_motion` is a `trajectory_msgs/JointTrajectory`-shaped path: the shape a
robot's trajectory controller would accept, one dense waypoint after another.

## Starter projects

Each starter (`starter/python`, `starter/c`, `starter/cpp`, `starter/rust`) is a placeholder, as
in Projects 2–4: a `Makefile` (`build`, `run`, `clean`, `test`), a `main` program that prints a
`TODO` line and idles, a `tests/` folder for your own tests, and the same small example of reading
a URDF with that language's supplied XML parser:

| Language | Supplied XML parser | Example |
|---|---|---|
| Python | standard library `xml.etree.ElementTree` | `src/urdf_example.py` |
| C | ezxml 0.8.6 (vendored in `third_party/ezxml/`) | `src/urdf_example.c` |
| C++ | pugixml 1.14 (vendored in `third_party/pugixml/`) | `src/urdf_example.cpp` |
| Rust | roxmltree 0.20.0 (vendored in `vendor/roxmltree/`) | `print_links` in `src/main.rs` |

The starters contain **no middleware and no nodes**. The natural route is to copy your Project 3
or 4 runtime into your chosen starter directory, keep its gateway, middleware, `param_server` and
URDF reader, and add the collision checker and the planners. Extend the `Makefile` so `make build` compiles
everything and `make run` starts what "Submission, building, and running" lists. See
`starter/README.md` in the student kit.
<!-- TODO: link the student kit's Drive folder here, as Project 4's page does. -->

### The student kit

This handout, the specs it links to, the four starters, and a submission script are available
pre-packaged as the **student kit**: a bundle with no other course-repo material, distributed by
course staff. Its `README.md` lists what is inside.

The kit ships no robot description and no planning worlds. `/plan_path_2d` needs neither: every
2-D problem arrives in its request. For `/plan_motion`, start from the example arm in
`spec/ROBOT_DESCRIPTION.md` and write small URDFs and sphere scenes of your own (see "Testing").

## Submission, building, and running

Submit a project root with a top-level `Makefile` providing:

```bash
make build
make run
make clean
```

Choose **one** supported implementation language: your `submission.tar.gz` extracts to one
project root whose direct contents include that submission's `Makefile`. If you have the student
kit, `./make_submission.sh <c|cpp|python|rust>` at its root builds a correctly shaped
`submission.tar.gz` from your completed starter directory (or `./make_submission.sh
path/to/your/project` for a project you keep elsewhere).

- `make build` is noninteractive, repeatable, and offline: the grading environment has no
  network. It must finish within the setup time limit (**180 s**, including extraction). Use
  only what the course environment provides (listed below) plus source you include in your
  submission, such as the vendored XML parser.
- `make run` launches your runtime in the foreground, exposing `127.0.0.1:9095`: your gateway,
  `param_server`, and whatever provides `/plan_path_2d` and `/plan_motion`. It needs **no** files, environment variables, or
  command-line arguments, and it starts with **no robot loaded**: every robot arrives as a
  `set_param` of `robot_description`, and every world arrives inside the request that uses it.
  Every service you implement must be answering within **10 seconds** of `make run` starting.
- `make run` must **not** start anything that publishes `/joint_states` or that sets
  `robot_description`.
- `make demo` is optional and never graded: use it for anything you want to show off.
- `make clean` removes generated artifacts.

**What the course environment provides** (the same for every project; nothing else is installed,
and nothing can be downloaded):

| | Available |
|---|---|
| All languages | Ubuntu 24.04; GNU Make, Bash, standard Unix process tools; CMake if you want it |
| Python | Python 3.12 and its standard library only: no pip packages (no numpy) |
| C | GCC 13 with C17, libc/POSIX, sockets and pthreads; cJSON (`#include <cjson/cJSON.h>`, link `-lcjson`) |
| C++ | G++ 13 with C++20, libc/POSIX, sockets and `std::thread`; nlohmann JSON (`#include <nlohmann/json.hpp>`, header-only) |
| Rust | Rust 1.85.1 and its standard library; one crate, `serde_json` 1.0.151 (with the crates it depends on), resolved offline: declare it as `serde_json = { version = "=1.0.151", features = ["float_roundtrip"] }`. Any other crate fails to resolve, unless you include its source in your submission as a path dependency, as the starter does with `roxmltree`. `starter/README.md` lists the exact crate versions for your `Cargo.lock` |

For random numbers, use your language's standard library (Python's `random`, C's `rand` or your
own small generator, C++'s `<random>`, or a few lines of xorshift in Rust, whose standard library
has no random number generator).

**Your own tests (optional, not graded).** You may also submit up to 25 pass/fail tests of your
own in a `tests/` folder, run with `make test` while `make run` is running in another terminal.
They come with your project into the course's mutation challenge, a separate activity that course
staff describe when it starts; the README's notes about it (your container, `autograde`, comments
removed) apply only there. `tests/README.md` in your
starter gives the rules. It is the same in every project, so its examples call earlier projects'
services (such as `/heap_sort`); `test_plan2d_example.py` next to it is the Project 5 example (a
2-D path around one obstacle, with an exact segment check).

## Autograder.io

**Grading is black-box using Autograder.io**, as in Projects 1–4: it extracts your project, runs
the Make targets in the offline course environment, launches your runtime with `make run`, and
connects externally to `127.0.0.1:9095` using the documented TCP/JSON protocol. It sends 2-D
planning problems, loads robots through `/param_server/set_param`, and asks for configuration-space
plans. It never reads your files, logs, or output. No frontend or visualization is part of
grading.

There is one hosted project, worth 100 points of extra credit (see "Grading"); there is no
checkpoint. Each test has a time limit that covers starting your runtime and several requests, so
keep startup fast and treat the spec's reply-time recommendations (5 s for a 2-D plan, 10 s for
`/plan_motion`) as ceilings, not targets.

**Raise your gateway's service-call timeout to at least 30 seconds** (the spec's SHOULD; a
shorter one risks failing slow plans). Your Project 1 gateway gives up on a service call after a
few seconds. A configuration-space plan can take several seconds,
longer in Python, and the spec allows a reply up to 20 seconds. A gateway that times out first
turns a correct plan into a failure.

**Do not hard-code version numbers.** Other robots may already have been loaded into your runtime
before the one you care about. A `version` means something only relative to the version
`set_param` returned.

## Request line size

> **Every hop in your runtime MUST carry lines of at least 1 MiB.** A URDF
> travels as one JSON string inside one line (the `set_param` request, and again the `get_param`
> reply your planning node reads), and a planned path with hundreds of points travels as one
> reply. **A fixed 64 KiB line buffer will fail; read until the newline**, in the gateway and in
> every node-to-node connection.

## Part A — The 2-D planner: `/plan_path_2d`

Part A uses **no robot description**: no parameter server, no URDF and no forward kinematics.
It needs only your gateway (from Project 1) and one service, `/plan_path_2d`. It is a good first
milestone: everything you learn writing RRT-Connect here carries over to Part B.

A point moves in the plane. The request gives a `start`, a `goal`, a rectangular `boundary`, a
list of circular `obstacles` (which may overlap each other and may extend past the boundary), a
`step_size` and a `max_iterations` budget. Reply with a `path`: a list of `[x, y]` points whose
first point is `start` and last is `goal`.

- A point is **valid** when it is inside the closed boundary and strictly outside every obstacle
  disc (`‖p − center‖ > radius`). A **segment** is valid when every point on it is valid.
- Every point of your path, and **every segment between consecutive points**, must be valid.
  There is no density, length or optimality requirement: any valid path is correct, and smoothing
  is allowed.
- Use `step_size` as your RRT extension step and stop after `max_iterations` samples. Every
  solvable problem you are sent is one that plain RRT-Connect with that step solves in well under
  a tenth of `max_iterations`, and its passages are at least `2 × step_size` wide.
- If `start` or `goal` is invalid, or no path exists (a goal sealed inside a ring of overlapping
  obstacles), never reply `found: true`. Reply `{"found": false}` with a `status` saying why,
  within the time bound.
- Reject malformed requests (`result: false` and a non-empty `status`), and keep answering
  correctly afterwards. The spec lists exactly what must be rejected.

Reply within 5 seconds (the spec's hard limit is 20). The spec's "`/plan_path_2d`" section has the
request and reply shapes, the exact validity definition, and the list of UNSPECIFIED inputs.

## Part B — Motion planning in configuration space: `/plan_motion`

Part B adds a robot. Everything below reads the robot from `robot_description`, exactly as in
Projects 3 and 4.

### Reading the robot

- Read `robot_description` with `/param_server/get_param`, on each request or by polling in the
  background.
- **Every reply of `/plan_motion` carries `values.description_version`**: the version you answered for (`0` if none was ever set). Within
  **2 seconds** of a `set_param` that returned version `V`, every reply must carry a version
  `>= V` and be computed for the description whose version it echoes. A planner that caches the
  robot, or the link boxes computed from it, must notice a new version.
- With no robot loaded, reject every request. If the newest description is invalid (by
  `spec/ROBOT_DESCRIPTION.md`, "Validity"), either reject every request or keep answering for the
  previous valid robot, and never crash; pick up the next valid description.

### Configurations, the base, and the scene

A **configuration** is `{"name": [...], "position": [...]}`, like a `sensor_msgs/JointState`. Its
coordinates are every movable joint (by name) plus three reserved **base coordinates**,
`base/x`, `base/y` (metres) and `base/yaw` (radians), which place the robot's root link in the
world: `T_base = Trans(base/x, base/y, 0) · Rz(base/yaw)`. A coordinate the configuration does not
name is `0`; unknown names are ignored; positions are used exactly as given, never clamped or
wrapped. With `base_dofs: false` (see below), the base stays at the world origin.

Every request carries its own **scene**: a `boundary` box and a list of `spheres` in the world
frame. Do not keep a scene from one request to the next.

### State validity: your collision checker

Every point of a `/plan_motion` path must be a **valid** configuration. Your planner tests
thousands of configurations per plan, so write the test as a function your planner calls directly.
(You may also offer it as a `/check_state_validity` service for your own testing; the spec gives
its recommended shape. It is not graded.) A configuration is valid when all three hold:

1. **Joint limits.** Every revolute and prismatic joint is within `[lower, upper]`. Continuous
   joints and base coordinates have no limits.
2. **Boundary.** The **base links** (the root link and every link attached to it through fixed
   joints only) stay inside the boundary: all 8 corners of each base link's box, in the world
   frame, inside it on x and y. Only base links, and only x and y: an arm may reach over the
   boundary.
3. **Obstacles.** No link **hits** a sphere.

There is no self-collision test. Reporting which condition failed (`"joint_limit"`,
`"outside_boundary"` or `"collision"`) makes your own debugging much easier.

**Collision detection: inflated AABB against a sphere.** This is the test from lecture, and the
spec defines it exactly:

- Each link has at most one **collision shape**: its first `<collision>` geometry, else its first
  `<visual>` geometry, else none (it never collides). Shapes are boxes, cylinders (axis along z)
  and spheres; meshes are never sent.
- The link's **box** lives in the link's own frame. Take the shape's own box, centred on the
  geometry frame; transform its 8 corners by the geometry `<origin>`; take the smallest
  axis-aligned box containing them. With a rotated origin this box is larger than the shape.
  That is intended. Compute the boxes once per description, not once per test.
- A link hits a sphere when the sphere's centre, carried into the **link's frame** by the inverse
  of the link's world pose (`T_base · T_root→link(q)`, your Project 3 FK), lies inside the box
  **inflated by the radius on every axis**: `min_i − r ≤ c_i ≤ max_i + r`.

The inflated test is conservative: near a box's edges and corners it reports a hit where the
sphere would just miss. Do not "improve" it with an exact sphere–box distance, which gives
different answers. Inverting a rigid transform needs no general matrix inverse:
`(R, p)⁻¹ = (Rᵀ, −Rᵀ·p)`.

The spec's "State validity" section gives each shape's box and the inclusive comparisons.

### Motion planning: `/plan_motion`

`/plan_motion` plans from a `start` configuration to a `goal` configuration in a `scene`. The
**planned coordinates** are every movable joint of the robot, plus `base/x`, `base/y` and
`base/yaw` when `base_dofs` is `true` (with `base_dofs: false` the base stays at the origin). With `base_dofs: true`, `base/x` and `base/y` are bounded by the
scene's boundary; `base/yaw` and continuous joints are unbounded and circular.

Reply with `found: true` and a `trajectory` (`joint_names` listing every planned coordinate once,
and `points`) such that:

- the first point is the start and the last the goal (within `1e-6`; modulo 2π for continuous
  joints and `base/yaw`);
- **every point is a valid configuration** in the scene;
- **consecutive points differ by at most 0.05 in every coordinate** (radians or metres), measured
  the short way round for continuous joints and `base/yaw`.

As in 2-D: never `found: true` for an invalid start or goal, or for a problem with no path, and
reply within the time bound (the spec recommends 10 seconds; the hard limit is 20); a solvable
problem must be solved, and every one you are sent is solved by plain RRT-Connect well within a
tenth of `max_iterations`. Reject malformed requests (no robot loaded, a malformed `start`, `goal`
or `scene`, a non-boolean `base_dofs`) with `result: false`, and keep planning afterwards. The
spec's "`/plan_motion`" section has the full contract.

## Implementation guidance

### RRT-Connect

```text
T_a ← tree rooted at start;  T_b ← tree rooted at goal
repeat max_iterations times:
    q_rand ← a random sample of the space
    if EXTEND(T_a, q_rand) did not get trapped, with q_new its new vertex:
        if CONNECT(T_b, q_new) reached q_new:
            return the path start → … → q_new → … → goal
    swap T_a and T_b
return "no path"

EXTEND(T, q):   q_near ← the vertex of T nearest q
                q_new  ← q_near moved one step (step_size) toward q, or q itself if closer
                if the motion q_near → q_new is valid: add q_new to T (parent q_near); advanced
                else: trapped
CONNECT(T, q):  repeat EXTEND(T, q) until it reaches q or is trapped
```

Check both endpoints first: if `start` or `goal` is invalid, answer `found: false` without
planning. Keep each vertex's parent so you can walk back from the meeting point to each root, and
remember that the goal tree's half of the path runs backwards. A linear nearest-neighbour search
is fast enough for these problem sizes. Seeding your random generator from the request's `seed`
(if present) or a fixed number makes your own debugging repeatable.

### The 2-D segment test

Test segments **exactly**, not by sampling points along them: a sampled check misses a thin
obstacle, or the corner of one, between two samples. The distance from a circle's centre `c` to
the segment `a–b` is the distance from `c` to its closest point on the segment:

```text
d = b − a
t = clamp(((c − a) · d) / (d · d), 0, 1)      (t = 0 if a = b)
distance = ‖c − (a + t·d)‖                    the segment touches the disc when distance ≤ radius
```

Because the boundary is a rectangle (convex), a segment is inside it exactly when both of its
endpoints are.

### Edges in configuration space

In C-space there is no exact edge test: validity is defined only at configurations. So **check
each edge at a resolution**: interpolate from `q_near` to `q_new` in sub-steps no larger than
0.05 in any coordinate (finer is fine), and test every intermediate configuration. Then
**densify the path you return** the same way, so that consecutive points differ by at most 0.05
in every coordinate. If your edge checks used the same (or a finer) resolution, every densified
point has already been checked; if not, check them before you reply. A planner may search with a
larger `step` than 0.05, but the path it returns is executed point by point, so every returned
point must be valid.

Choose your C-space step and sampling ranges to suit the coordinates: joint limits for revolute
and prismatic joints, `[−π, π)` for continuous joints and `base/yaw`, the boundary for `base/x`
and `base/y`.

### Wrapped coordinates

Continuous joints and `base/yaw` are circles, not lines. When you measure distance,
interpolate, or densify, use the wrapped difference `δ = wrap(q_b − q_a)` into `[−π, π]` and step
from `q_a` by fractions of `δ`: going from 3.1 to −3.1 is a 0.083 rad step the short way, not
6.2 rad the long way round. Interpolating them linearly inserts points the long way round, which
you never checked and which break the 0.05 density bound. Revolute joints are **not** wrapped:
their limits forbid going round, and a planner that wraps them returns configurations outside the
limits. Your path's endpoints must still equal the start and goal (modulo 2π for the circular
coordinates): end the path on the goal's own value.

### Keep the runtime responsive while planning

A plan can take seconds. Run planning so it never blocks your gateway or your other services: in
a separate node (process), or on its own thread. Your gateway must keep routing other traffic
while one service call is in progress, and its call timeout must be at least 30 seconds (see
"Autograder.io").

## Testing

Test the way Autograder.io does: as an external TCP/JSON client of your running runtime on
`127.0.0.1:9095`. A few lines of Python ask for a 2-D plan:

```python
import itertools, json, socket

sock = socket.create_connection(("127.0.0.1", 9095))
stream = sock.makefile("rwb")
ids = itertools.count()

def call(service, args):
    call_id = f"call-{next(ids)}"
    stream.write((json.dumps({"op": "call_service", "service": service, "id": call_id, "args": args}) + "\n").encode())
    stream.flush()
    for line in stream:  # skip other traffic until our reply arrives
        reply = json.loads(line)
        if reply.get("op") == "service_response" and reply.get("id") == call_id:
            return reply

reply = call("/plan_path_2d", {
    "start": [0, 0], "goal": [4, 0],
    "boundary": {"min": [-1, -2], "max": [5, 2]},
    "obstacles": [{"center": [2, 0], "radius": 0.5}],
    "step_size": 0.25, "max_iterations": 5000})
print(reply["result"], reply["status"], reply["values"].get("found"), len(reply["values"].get("path", [])))
```

Things worth testing yourself:

- **2-D worlds.** Open space; one obstacle on the straight line; a wall of overlapping circles
  with one gap; obstacles that extend past the boundary; a start inside an obstacle; a goal
  sealed inside a ring of overlapping circles (it must answer `found: false` in time). Check
  every segment of your path with the exact test above, independently of your planner (the
  starter's `test_plan2d_example.py` does).
- **Validity by hand.** One box link and one sphere: move the sphere along an axis and check the
  verdict flips exactly at `half-size + radius`. Then rotate the joint, add a geometry `<origin>`
  with an `rpy`, use a cylinder (its axis is z), and move the base.
- **Plans.** A 2- or 3-joint arm among a few spheres, with and without `base_dofs`. Check your own
  reply independently of your planner (for example, a small validity check written by hand for
  that robot in your test, or your own optional `/check_state_validity`): every point valid, the
  endpoints right, every coordinate step ≤ 0.05 (wrapped for continuous joints and `base/yaw`). Then a problem with no
  path: a one-joint arm whose swing is blocked by a sphere, with limits that forbid going round.
- **Reloads.** Load one robot, plan, load a different one with the same joint names, plan again.
- **Line size.** A robot of your own with a few thousand fixed links (well over 64 KiB), and a
  plan with hundreds of points.

## Common pitfalls

- **Checking only the points of a 2-D path**, not its segments.
- **Reusing a Project 3/4 parser that reads only `<visual>`.** A link may have a `<collision>` and no
  `<visual>`; read the first `<collision>` first (`spec/MOTION_API.md`, "Collision geometry").
- **Ignoring the boundary**, or testing it on every link instead of the base links only.
- **A sphere centre left in the world frame.** Carry it into each link's frame with the inverse
  of the link's world pose.
- **Forgetting to inflate by the radius**, or using an exact sphere–box test instead of the
  inflated one.
- **Ignoring the geometry `<origin>`**, or not re-axis-aligning the box after a rotated origin.
- **The base pose ignored**: `base/x`, `base/y` and `base/yaw` move every link, and the spheres
  are tested after that transform.
- **Clamping** a start or goal into its limits instead of reporting it invalid.
- **A path that is not dense**, or that wraps the long way round a continuous joint.
- **Wrapping revolute joints.** Only continuous joints and `base/yaw` are circular.
- **Dropping base coordinates** from `joint_names` when `base_dofs` is `true`.
- **No iteration budget.** A problem with no path must end in `found: false` within the time
  bound.
- **A planner that blocks the gateway**, or **a short gateway timeout** (at least 30 s).
- **A fixed-size line buffer** anywhere. Read until the newline.
- **Publishing `/joint_states`** from your own runtime.
- **Hard-coding version numbers.** Compare against the version `set_param` returned.

## Grading

Project 5 is **extra credit**; course staff decide how its points convert into your course
grade.

| Category | Weight |
| --- | ---: |
| A. 2-D RRT-Connect (`/plan_path_2d`) | 40% |
| B. Configuration-space RRT-Connect (`/plan_motion`) | 60% |
| **Total** | **100%** |

Both categories are graded by Autograder.io. There is no checkpoint.

**A. 2-D RRT-Connect** checks `/plan_path_2d` on worlds with one or two obstacles, cluttered
worlds of overlapping circles, and maze-like worlds derived from the course's KinEval worlds:
endpoints, every point and every segment valid; invalid starts and goals; an unreachable goal
answered in time; and error replies that leave your service running.

**B. Configuration-space RRT-Connect** checks `/plan_motion` on fixed-base arms among spheres, a
real KinEval robot description sent unmodified, and a mobile base through a doorway: endpoints,
every point valid (joint limits, link boxes against spheres, base links inside the boundary),
the 0.05 density (wrapped where circular), and the planned coordinates; invalid starts and goals;
problems with no path answered in time; error replies; and planning for a reloaded robot. Your
collision checker is graded through these paths: a checker that is wrong returns invalid points,
or misses paths that exist.

**Optional, ungraded.** A `/check_state_validity` service, RRT-Star (Karaman and Frazzoli), path
smoothing or shortcutting, timing the trajectory, executing the plan on a simulated robot, and a
viewer of your own behind `make demo` are natural extensions. None of them is part of this
project's grading.
