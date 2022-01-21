Welcome to the BlocBenchs wiki!

## Install

1. Download Pharo 10

2. Load the baseline with:

```smalltalk
Metacello new
	baseline: 'BlocBenchs';
	repository: 'github://pharo-graphics/BlocBenchs/src';
	load.
```
When loading warnings pop up, click on Proceed or Load.

3. After load finished, open Iceberg and revert any change in "Bloc" and "pharo-beacon" projects (didn't invest time yet in achieving a clean install).


## Alternative Install

We have a build script that downloads Pharo and loads the project.
It's prepared to work on MacOS, Linux and Windows (tested with the bash shell terminal that comes with git for Windows).

To use it:
1. Clone this repository (this will be the `<repo_path>`)
2. Create anywhere in your system a directory where the image will be build, and open a terminal there.
3. Execute `<repo_path>/scripts/build.sh`

## Executable Entry-Points

- Check class comment of `PCBlocBenchmarker`
- Evaluate `BlCanvasBenchmarkRunner class>>#exampleInspect`
- See class-side examples of `BlCanvasBenchmarkRunner`

