[Home](home) > **Test Models**

This topic contains detailed information about the OpenM++ `test_models` utility, which can build, run, and compare model results across platforms, or between different versions of the same model during incremental development.

#### Topic contents
* [Introduction](#introduction)
* [Usage](#usage)
* [Example 1](#example1): Preparation
* [Example 2](#example2): Creating the first set of reference outputs
* [Example 3](#example3): Comparing results across platforms - Windows vs. Linux
* [Example 4](#example4): Comparing results across platforms - OpenM++ vs. Modgen
* [Example 5](#example5): Comparing results after a model code change
* [Example 6](#example6): Updating the reference outputs
* [Example 7](#example7): Routine test of a model using Debug mode

### Introduction

Test_models can be thought of as a distant descendant of comparedb.pl but was developed independently.  It is more powerful, designed to integrate with a model development workflow, and much more efficient. It is efficient enough that it can be used routinely in model development workflow cycles, even for large models (using a small sized Default simulation).  I use it perhaps 3-4 times per hour or more when doing any model development.

When used routinely to assess the effects of incremental model changes, test_models can help to identify bugs in model logic.  It highlights when model changes have unexpected effects in model outputs (all cells of all tables).

It also works with Linux and MacOS, and we use it to compare outputs of ompp model versions across platforms.  Such differences are rare, and are typically caused by errors in model logic (often due to bad C++ code in models, eg use of uninitialized variables).

Test_models works with the x-compatible model folder structure (see model examples in ompp distribution, and example output below).  It places all results in a folder named ‘test_models’, which has a hierarchical structure.  It organizes comparisons in two dimensions.  The first dimension is {reference, current}.  The user can tell test_models to move ‘current’ results to ‘reference’ results, to create a new point of reference for future output comparisons for evolving models.  The second dimension is the platform ‘flavour’ {modgen, ompp-windows, ompp-linux, ompp-macos}.  Arguments to test_models determine where model results will be stored and which comparisons will be performed after test_models does the requested runs.  For speed and ease of use, model table outputs are converted to three forms: full precision, rounded precision, and digest (a short string of characters).  The use of rounded precision eliminates most (but not all) spurious differences, eg differences at 6-7th decimal place or less.  The use of digests makes it possible for test_models to determine whether two versions of a table differ, at blinding speed, with no cell-by-cell comparisons required.

Test_models can compare results of Modgen and ompp versions of models (reads the DB of each and outputs into a common comparable format as csv).  This was very useful in the early days of ompp development.  It also identified numerous bugs in Modgen.  

Test_models is my ‘go to’ tool for x-compatible model conversion.  I break x-compatible model conversion into atomic steps and use test_models after each atomic change to model source.  The comparisons relevant during x-compatible model conversion are 
1.	current(modgen) vs. reference(modgen)  - modgen results should remain identical at each atomic change to model source.
2.	current(ompp) vs. current(modgen) – after the model code is x-compatible, when the ompp version can be built with no compiler errors, the model can be run in both versions and model results should be identical.  Sometimes they are not, in which case the tables which differ sometimes provide a clue.  When tracking down the cause of a difference, it can be useful to simplify the Default scenario and run test_models again, to see which area of the model is responsible for the difference.  For example, if all tables differ, but when and turns off immigration in the Default scenario all differences disappear, one knows that the immigration code is somehow responsible.  It can also be useful to turn on event tracking in the model, with a small enough simulated population because those files can be huge.  If test_models indicates that the two event tracking files are identical, but table results are different, then the cause is likely a Modgen tabulation bug (or, possibly, an ompp table bug, although it has been a long time since I last found one of those).

Test_models is also my ‘go to’ tool for model development.  I break model development into small atomic steps to help identify unexpected changes in model outputs.  I typically structure model changes so that Default parameters and code changes should have no effect on outputs, eg by turning a new model option off in Default parameters.  That can identify whether the new model code, when disabled using the new parameters, has unexpected effects on other parts of the model (it should not).  The comparisons I use for model development are
1.	current(ompp) vs. reference(ompp)  - model results from incremental changes should affect only new tables or expected interactions among model components.  Once verified, I tell test_models to copy the ‘current’ results to the ‘reference’ results to create a new reference for the next set of atomic change to model code.

If one prefers to work in the Modgen environment for model development, one can instead use

1.	current(modgen) vs. reference(modgen) - see notes above.
2.	current(modgen) vs. current(ompp) – from time to time, build the ompp version to identify if non x-compatible code has crept into the model source, and rectify if so.

Test_models also standardizes the detailed event trace outputs (if activated) in ompp and Modgen models so that they are comparable and readable.  This can identify precisely when a simulation diverges in the Modgen and ompp versions of a model, or in (for example) two ompp versions of a model.  This is useful for hard-to-understand differences in simulations, where differences are unexpected.  If the time and event of earliest divergence is insufficient to understand the cause, that information provides what’s required to set conditional breakpoints for a parallel debugging session of the Modgen and ompp versions of the model, stepping through the simulation in each of the two VS debugging sessions, to identify the precise code location responsible for the divergence in the simulation in the two versions.

Test_models also notes some tombstone information about each set of outputs, eg the modgen version.  It also keeps a copy of the model log output and build log output.  Test models also reports how long the model build takes, and how long the model run takes.

Test_models has evolved significantly since the first version, and that evolution continues.  It contains some older code which predates the creation of our ompp tools dbcopy and oms.  Instead, test-models reads directly from an ompp DB.  That older code should be converted to use the utilities, and respect the layered ompp architecture.

Test_models can run and process a single model, or multiple models in subfolders of a ‘models’ folder.  This is useful to test changes to ompp, and not typically useful for model developers.

[[back to topic contents]](#topic-contents)

### Usage

The test_models utility is a Perl script in the `OM_ROOT/Perl/test_models.pl`.  For the convenience of Windows users who may not have Perl installed, a stand-alone compiled version is in the `OM_ROOT/bin/test_models.exe`.

**Forthcoming content**

[[back to topic contents]](#topic-contents)

### Example 1

**Forthcoming content**

[[back to topic contents]](#topic-contents)

### Example 2

**Forthcoming content**

[[back to topic contents]](#topic-contents)

