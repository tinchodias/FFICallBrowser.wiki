Welcome to the FFICallBrowser wiki.


## Installation

Evaluate:

```Smalltalk
Metacello new
	baseline: 'FFICallBrowser';
	repository: 'github://tinchodias/FFICallBrowser';
	load
```


## Example 1

Evaluate `FFICallAnalysisPresenter openOnAllCalls` and you will see the following browser. The usual cmd+n and cmd+b shortcuts are available on the selected item.

<img width="598" alt="Screenshot 2023-12-14 at 17 57 59" src="https://github.com/tinchodias/FFICallBrowser/assets/3044265/bf8c0d16-61ea-43da-84ea-e1cdfff3c7e7">

## Example 2

Inspect the following script to open an inspector with all functions that begin with `cairo_` and belong to a package that begins with `Athens`:

```Smalltalk
FFICallAnalyzer new
	methodSelectionBlock: [ :aFFICall |
		(aFFICall functionName beginsWith: 'cairo_') and: [
		aFFICall method package name beginsWith: 'Athens'] ];
	run;
	newAnalysis.
```

<img width="712" alt="Screenshot 2023-01-05 at 22 34 44" src="https://user-images.githubusercontent.com/3044265/210911750-607bc412-0d58-4eb1-9566-e57e34b4bac9.png">

The analysis implements `openBrowser`, which you can use to type and search, and open method in Calypso on double-click.

Note in this case the list of functions is not sorted alphabetically (send `sortByFunctionName` to the analysis).