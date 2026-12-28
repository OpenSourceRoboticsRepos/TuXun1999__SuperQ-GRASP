# CLAUDE.md

SuperQ-GRASP (ICRA 2025, arXiv 2411.04386): grasp poses on large objects. A NeRF snapshot (instant-ngp) gives a mesh, Marching
Primitives splits it into superquadrics, and grasps are sampled on the superquadric nearest to the gripper, then kept if they
pass a collision and an antipodal test on the mesh.

## Layout
- `preprocess.py`: snapshot -> `target_obj.obj` (GPU, pyngp), SDF csv (mesh2sdf), superquadrics (`Marching_Primitives/sq_data/<object>.p`)
- `grasp_pose_prediction/grasp_sq_mp.py`: the method (`predict_grasp_pose_sq`); `superquadrics.py`: grasp sampling (np.random)
- `grasp_pose_prediction/grasp_contact_graspnet.py`: Contact-GraspNet baselines and their evaluation
- `utils/mesh_process.py`: `collision_test`, `antipodal_test`, `depth_map_mesh`
- `baseline_comparison.py`: Table I comparison of `sq_split`, `cg`, `cg_depth`; one viewpoint only as shipped (line 142)
- `grasp_target_obj.py`, `pose_estimation/`, `spot_connect.sh`: the Spot robot part (not covered by the Docker demo)

`instant-ngp`, `contact_graspnet_pytorch`, `LoFTR` are expected as folders in the root and are git-ignored.

## Docker replication (docker/)
- `Dockerfile.demo`: stage 1 compiles only pyngp (no GUI/OptiX/Vulkan, Pascal code + PTX); stage 2 Ubuntu 20.04, Python 3.8, torch 2.4.1 cu121
- `run_demo.sh`: stages `fetch mesh split compare check summary`; variables `OBJECTS`, `SEEDS`, `VIEWS`, `STAGES`, `WORK`, `COMPARE_TIMEOUT`
- `run_comparison.py`: runs an untracked copy of `baseline_comparison.py` over all viewpoints with a seed; optional `GPU_LOCK` file
- `check_grasps.py`: independent collision/contact check; `summary.py`: comparison with `paper_table1.csv` and the verdict

Build: `docker build -f docker/Dockerfile.demo -t osrr/tuxun1999__superq-grasp:demo .`
Run: `mkdir -p out && docker run --init --rm --gpus all --user "$(id -u):$(id -g)" -v "$PWD/out:/work" osrr/tuxun1999__superq-grasp:demo`

The gripper distance is 1.6 m x `nerf_scale` (README example: 4 / 2.5). With the script's default (4 NGP units) and
`nerf_scale` 1.5 the object is beyond the 2 m depth range of the depth baseline.
