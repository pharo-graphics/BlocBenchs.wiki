Welcome to the BlocBenchs wiki!

NEWS!!!
Bloc v1.0.0 and Alexandrie v1.0.0 are released, and now we will start using 'master' branch of all repos and so abandon 'dev-1.0' (code already merged to master on each repo). 


## Install

1. Download Pharo 11 (Bloc requires changes merged after Pharo 10)

2. Load the baseline with:

```smalltalk
EpMonitor disableDuring: [
  Author useAuthor: 'Load' during: [
    [	Metacello new
        baseline: 'BlocBenchs';
        repository: 'github://pharo-graphics/BlocBenchs:dev-1.0/src';
        onConflictUseIncoming;
        ignoreImage;
        load.
    ]	on: MCMergeOrLoadWarning
      do: [ :warning | warning load ] ] ]
```


## Alternative Install

We have a build script that downloads Pharo and loads the project.
It's prepared to work on MacOS, Linux and Windows (tested with the bash shell terminal that comes with git for Windows).

To use it:
1. Clone this repository (this will be the `<repo_path>`)
2. Create anywhere in your system a directory where the image will be build, and open a terminal there.
3. Execute `<repo_path>/scripts/build.sh`


## Executable Entry-Points

- Run examples at class-side of `PCBenchmarker`
- Run examples at class-side of `BlProfileRunner`
- Run `BlMouseMoveBenchmark class>>#exampleRun`
- Run `PCMeanConfidenceIntervalPrinter class>>·example`
