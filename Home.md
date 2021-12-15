Welcome to the BlocBenchs wiki!

## Install

Load the baseline in Pharo 10 with:

```smalltalk
Metacello new
	baseline: 'BlocBenchs';
	repository: 'github://pharo-graphics/BlocBenchs/src';
	load.
```
When loading warnings pop up, click on Proceed or Load.

Alternatively, there is a build script that downloads Pharo and loads the project.
It should work in MacOS, linux and Windows (with MINGW64).
To use it, clone this repository, create a directory and execute `<this_repo>/scripts/build.sh`, 

## Entry Points

- Check class comment of `PCBlocBenchmarker`
- Evaluate `BlCanvasBenchmarkRunner class>>#exampleInspect`
- See class-side examples of `BlCanvasBenchmarkRunner`

