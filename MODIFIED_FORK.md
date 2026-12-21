# Modified fork and build pipeline

This repository is an independently maintained modified fork of Unreal Engine 5.9. It is maintained by cuporaft001 and is not an official Epic Games distribution or an Epic-supported project.

## License

The engine source and any code derived from it are licensed under the Epic Games Unreal Engine End User License Agreement in [LICENSE.txt](LICENSE.txt). The EULA must accompany redistributed source. Do not relicense Unreal Engine code under MIT, GPL, or another license. Recipients are responsible for accepting and complying with the EULA, including any seat or royalty obligations applicable to their use.

## Build automation

- `.github/workflows/ue5-engine-build.yml`: Win64 UnrealEditor compilation with resumable, SHA-256-verified checkpoints split into sub-1.9 GB chunks.
- `.github/workflows/ue5-engine-package.yml`: restores a completed checkpoint and publishes timestamp-preserving release chunks. Release notes identify this as an independently maintained modified fork.
- `.github/workflows/ue59-engine-finish.yml`: dispatches the build and packaging chain for a specific source commit.
- `.github/workflows/ue59-engine-launch.yml`: branch-triggered launcher for the reusable build workflow.

The default build source reference is `57158df66100894d30bfab1ef1050c8ca62b4707`, verified as Unreal Engine 5.9. A workflow run is not proof of a successful build: only a published engine Release containing the completed binaries and verified manifest confirms that milestone.
