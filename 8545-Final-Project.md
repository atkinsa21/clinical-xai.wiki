### Jump To:
> [Documentation](https://github.com/atkinsa21/clinical-xai/wiki/8545-Final-Project/_edit#final-project-documentation)

## Progress Updates
### Status Update #1 (04/14)
* **Initial project set up** -- I had worked on building the main skeleton and directory structure for my Python CI/CD project. I had also created a GitHub Actions workflow file to build the package automatically on every push and pull request to `main`. As of this update, I haven't been able to get my CI Build workflow to pass since I don't have any tests implemented (for pytest to run) or code to format/lint (with ruff). 
* **Initial Research** -- This is my first time working on a python packaging development project, so there was a lot of researching I wanted to do to understand the best practices for testing, formatting, and building in Python. I was able to understand a lot more on how to structure a Python dev project and how to write Python's CI/CD configuration file: `pyproject.toml`. My `pyproject.toml` version is not yet complete since I don't have much of a codebase yet, and I imagine that I'll be continually editing that file as I work more on my project. 
### Status Update #2 (04/21)
* **04/21 Status Update Overview** -- Over the past week, I have worked a lot on implementing the initial backend component consisting of loading a `.onnx` file that represents an AI model inference, creating `Explainer` classes that instantiate different `sklearn` model configurations from the `.onnx` file, and evaluating the specific model's performance/shap values to format into an html dashboard file.

**My ci-build.yml workflow finally passed !!!**
### New Repo Additions
1. `model.py` -- This `OnnxModel` class acts as a wrapper for a specific inference session to load the output labels, feature names, and input names. This class contains `predict(X)` and `predict_proba(X)` methods that will return the model session outputs from the given input dataframe.
2. `explainers/base.py` -- This is the base class for all model explainer types (Tree, XGBoost, classification, regression, etc.). This is the interface that all explainer classes will implement. Abstract methods include: `predictions()`, `shap_values()`, and `metrics()` to calculate the predictions, shap values, and performance metrics needed to evaluate model performance. 
3. `explainers/classifier.py` -- This is an explainer class for binary classification algorithms.
4. `tests/test_*.py` -- Following TDD approach, I wrote a suite of tests for each .py class I added to my project before implementing all methods within. All tests passed before committing and pushing new code changes to my dev branch.

### For Next Week
Next steps include implementing an analysis class to create plots and generate additional information to include in the final dashboard. I plan to use shap-based plotting methods to make things easier. I may also be adding an 'ethical evaluation' class that will review the explainability results and identify any weaknesses or areas for improvement when it comes to implementing ML models safely and ethically. This class would focus on input variables that are subject-specific (like demographics) and are sensitive to any potential biases encoded within the data. 

I also need to create the dashboard class where I will format the html file and export it to the user; here, I'd like to have collapsable tabs/sections where the user can look into additional model information if they wish to. For end-users with minimal expertise, I don't want to overwhelm them with a bunch of immediate detail that may be unnecessary. 

Lastly, I am hoping to demonstrate this with an example dataset in `clinicalxai/datasets` in a Jupyter notebook that will live in `demo/` in order to show future users how to work with clinicalxai within their Python ML projects.

## Final Project Documentation
### Part A - What Was Completed
I was able to complete most, if not all, of the features I had hoped to have in my package. I was able to implement the remaining features listed in last week's [status update](https://github.com/atkinsa21/clinical-xai/wiki/8545-Final-Project/_edit#for-next-week), which included implementing the plotting/metrics functions, feature variable ethical flagging, formatting/exporting an html file, and the demo notebook with example dataset. 

i. **What Was Deferred:**
* In the long run, I want to use this as a GitHub Action, so the XAI report can be created automatically.
* My package is limited to only sklearn binary classification models, so next I would want to implement more explainer classes (like XGBoost, Regression, Random Forest Classifiers, etc.). This is only because `SHAP` handles each model's value calculations separately, and my package would need to be able to handle that as well.
* Once I feel comfortable enough with error handling, html layout configuration, and including more explainer options, I will publish my package to PyPI and upgrade the version to 1.0.0 to be available for public use. 

### Part B - Steps to Build
Since I was able to publish my package to TestPyPI, installing my package is very simple since users do not need to manually build the wheel/sdist artifacts or install any required dependencies (See Install section in README for details).

i. **Artifacts Produced:**
* sdist (.tar.gz archive) and wheel (precompiled binary from sdist)
* screenshot from my build:
<img width="597" height="195" alt="Screenshot 2026-04-28 at 3 01 17 PM" src="https://github.com/user-attachments/assets/c8e2767c-fdfd-4221-8821-417ddff232fa" />

ii. **Build Script:**
* Users do not need to build the source code from scratch, and there was no build script I needed to make myself (used hatchling backend build tool and python's own build command)

iii. **Tech Stack:**
* Again, the dependencies needed to use my package are maintained in the `pyproject.toml` file and is part of the package installation process. There are not specific versions required for each dependency, as long as the version is compatible with python version 3.12 (pip/venv handles that)

### Part C - Steps to Execute
i. **How to Install:**
* The artifact itself does not need to be installed anywhere, and the user may install the package via pip (or conda/mamba if they use a different package manager besides venv) 
*  Installing from pip will download the package and associated dependencies to a virtual environment. The package can then be executed within that environment.

ii. **How to Start:**
* Just as you would with any other python package, users can import the package into their python script.
* The Quick Start section of the README covers in more detail how to specifically import and use `clinicalxai`.

iii. **See it Work**
* Following the steps outlined in the Quick Start guide, `render_report()` will return the output path to your newly created html report. You can then open it in any browser to see the results.

### Part D - Known Defects
* I am not aware of any runtime bugs in the latest version, but I am sure something would break if used on data or models that do not fit the current specifications. I have explicitly stated in the README that only binary classification `sklearn` models are compatible with `clinicalxai`, and I plan to implement more explainers in future versions to work with more model types. 
* Another potential issue I could see happening would be how `clinicalxai` handles NaN's within the dataset. However, since I use other packages (`sklearn`, `shap`) for calculating the performance metrics, shap values, and model predictions, any errors would be raised from their error handling methods. I did not have enough time to test this myself, but definitely is marked as a future todo. 

### Part E - References and AI Use
i. **Tutorials Used:**
* [pyOpenSci](https://www.pyopensci.org/python-package-guide/tutorials/publish-pypi.html) has been an incredible resource for me to use regarding python package development, building, and publishing. I've used their many tutorials to guide me on creating the `pyproject.toml` file and organizing my project's directory structure to ensure that I was following Python CI/CD best practices.
* [explainerdashboard](https://github.com/oegedijk/explainerdashboard/tree/master) and [shap](https://github.com/shap/shap) have also been great reference repos for me while developing my package. `clinicalxai` is heavily inspired by these repos for creating and exporting model evaluation metrics and visualizations, so I've constantly referred back to their codebases to see how they've implemented and organized specific modules to use as an example/starting point for myself.

ii. **AI Use:**
* I used Claude Code as an aid/resource to use throughout my project mainly for asking implementation questions for tools I haven't worked with before. I made it very clear from the beginning to never immediately write entire implementation details and only outline method signatures to potentially include in the module I was prompting about. More specifically, I used Claude Code to act as my "project manager" by (1) Helping me organize my thoughts on the features I wanted to include and telling me what was actually doable in 3 weeks, (2) reviewing my test suites to outline additional tests to add in order to improve coverage, and (3) creating plans to outline the tasks I needed to complete for the specific package module I was working on at the time. 

Below are screenshots demonstrating the type of interactions I'd have with Claude code:

* **Feature Implementation Chat:**
<img width="789" height="683" alt="Screenshot 2026-04-28 at 4 15 25 PM" src="https://github.com/user-attachments/assets/1147eab4-bfc4-4b2e-900f-997da1d48fba" />

* **Testing Review Chat:**
<img width="774" height="317" alt="Screenshot 2026-04-28 at 3 59 05 PM" src="https://github.com/user-attachments/assets/4a0c4243-2b31-47c7-a496-128c6951e611" />

* **Task Planning Chat:**
<img width="551" height="936" alt="Screenshot 2026-04-28 at 4 01 42 PM" src="https://github.com/user-attachments/assets/a5cbbc45-4e45-423a-9de0-fc975b772b8d" />



