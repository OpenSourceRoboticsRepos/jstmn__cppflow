# CppFlow

Cartesian path planning for redundant arms (ICRA 2024). Given an end-effector path, the planner samples K=175
joint-space paths with IKFlow (a generative IK network), picks the best combination by dynamic programming and
optimises it with Levenberg-Marquardt on the GPU.

- HEAD is a later rewrite (uv, ruff). The paper's version is commit `2b6ad30` (poetry, Python 3.8).
- Paper version: `scripts/benchmark.py` (Table I), `cppflow/planners.py` (pipeline), `cppflow/search.py` (dynamic
  programming), `cppflow/optimization.py` (optimiser, time limit `TMAX`), `cppflow/plan.py` (validity check),
  `cppflow/problems/*.yaml` and `cppflow/paths/*.csv` (problems).
- Depends on the author's `jrl` (robots, kinematics, collisions) and `ikflow` (networks, downloaded on first use).

## Docker
`docker/Dockerfile.demo` fetches `2b6ad30` and its pinned `jrl` and `ikflow`; the checkout itself is not used.

    docker build -f docker/Dockerfile.demo -t osrr/jstmn__cppflow:demo docker
    mkdir -p models out
    docker run --rm --init --gpus all -u $(id -u) -v $PWD/models:/home/demo/.cache/ikflow -v $PWD/out:/out \
        osrr/jstmn__cppflow:demo                          # demo, 1 to 2 minutes
    # append `bash /demo/run_all.sh` for the whole of Table I (13 problems x 10 runs, resumable)

- `docker/run_benchmark.py`: one problem with the settings of `scripts/benchmark.py`; keeps every trajectory.
- `docker/check_paths.py`: independent check (own kinematics, python-fcl). `MESHES=visual` uses the visual meshes.
- `docker/summarize.py`: comparison with Table I. `docker/criterion.txt`: pass criterion.
