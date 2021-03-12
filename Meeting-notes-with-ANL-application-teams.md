### Meeting with CANDLE
- Attendees: Min, Xiaodong, Arvind Ramanathan
- CANDLE team has examples for using several different AI techniques: active learning, reinformance learning, surrogate model.

- Resources for surrogate model projects:
    - https://www.biorxiv.org/content/10.1101/2020.11.19.390187v1.abstract
      #### Summary 
      **Domain Application:** study the mechanisms of infectivity of the SARS-CoV-2 spike protein.  
      **Traditional physical approach:** a number of experimental methods, including x-ray crystallography, cryoelectron (cryo-EM) microscopy, 
        and cryo-EM tomography.   
      **Surrogate model:** all-atom molecular dynamics (MD) simulations.  
      **Computational challenges:** MD simulations generate tremendous amounts of data. For example, the simulations of the WE sampling of the spike protein’s closed-to-open state generated over 100 terabytes of data. It imposes a heavy burden on understanding the intrinsic latent dimensions along which large-scale conformational transitions can be characterized.  
      **Solutions:** AI-driven multiscale MD simulations. It collectively couples these breakthrough simulations with artificial intelligence (AI) based methods as part of an integrated workflow that transfers knowledge gained at one scale to ‘drive’ (enhance) sampling at another.  
      **experiment environments:**
      - hardware: TACC Frontera and ORNL Summit systems; V-100 GPUs
      - software: CuPy, NVIDIA NSight Compute 2020 GPU profiling tool, Intel msr-tools
      - observations: training performance: it is rather lightweight that cannot utilize the full GPU and thus only delivering 20% of theoretical peak performance. NAMD simulation performance: with the increase of the compute node, the speedup increases but the scaling efficiency decreases, i.e., the performance improvement is sub-linear.
    - https://www.sciencedirect.com/science/article/abs/pii/S0959440X20302190
    - https://github.com/DeepDriveMD/DeepDriveMD-pipeline
    - https://github.com/DeepDriveMD/GordonBell

- How to start deployment: Arvind will introduce developer Alex to help us deploy gordonbell work on ThetaGPU
- TODO: summary the above two papers and follow up with Arvind and Alex for deployment

### Meeting with OpenFoam (CFD application)
- Attendees: Min, Xiaodong, Romit Maulik
- Interesting simulation v.s. surrogate tradeoff:
  To achieve required accuracy, surrogate model can only be designed to replace smaller computation step. Consequently more steps are needed when running with surrogates. Thus overall performance can vary as `overall time = reduced time-per-step * increased num-of-steps`

- Resources:
    - https://github.com/argonne-lcf/TensorFlowFoam
    - https://github.com/argonne-lcf/sdl_ai_workshop
    - PythonFOAM: In-situ data analyses with OpenFOAM and Python (same insitu infra as in https://github.com/argonne-lcf/sdl_ai_workshop/tree/master/05_Simulation_ML)


- Plasma fluid model closures (https://arxiv.org/abs/2002.04106): Not good start. The conclusion of this work was that interaction with surrogate model is not good way to go?

- TODO:
    - Xiaodong: add paper summary and source of the SC20 paper
    - Try toy program in https://github.com/argonne-lcf/sdl_ai_workshop/tree/master/05_Simulation_ML and then deploy PythonFOAM on Bebop (have trouble to install openform on theta)

