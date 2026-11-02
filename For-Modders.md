# For Modders

Source: [https://github.com/xianson/se2-mech-legs-mod](https://github.com/xianson/se2-mech-legs-mod)

- `Scripts/Simulation/Core` - the game-free walker: leg types, IK, gait, contact solver, balance. Laws in `docs/LAWS.md`.
- `Scripts/Simulation/Legs` - the game side: blocks, segment grids, forces, the recorder.
- `Tests/` - offline suites compiled from the literal mod sources (`dotnet run` in each).
- `docs/DESIGN.md` - the design.

The model binaries are not in the repo; they ship with the Workshop item.
