### Meeting with CANDLE
- Attendees: Min, Xiaodong, Arvind Ramanathan
- CANDLE team has examples for using several different AI techniques: active learning, reinformance learning, surrogate model.

- Resources for surrogate model projects:
    - https://www.biorxiv.org/content/10.1101/2020.11.19.390187v1.abstract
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

