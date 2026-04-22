# CSC-8545 Final Project Progress Updates
## Status Update #1 (04/14)
* **Initial project set up** -- I had worked on building the main skeleton and directory structure for my Python CI/CD project. I had also created a GitHub Actions workflow file to build the package automatically on every push and pull request to `main`. As of this update, I haven't been able to get my CI Build workflow to pass since I don't have any tests implemented (for pytest to run) or code to format/lint (with ruff). 
* **Initial Research** -- This is my first time working on a python packaging development project, so there was a lot of researching I wanted to do to understand the best practices for testing, formatting, and building in Python. I was able to understand a lot more on how to structure a Python dev project and how to write Python's CI/CD configuration file: `pyproject.toml`. My `pyproject.toml` version is not yet complete since I don't have much of a codebase yet, and I imagine that I'll be continually editing that file as I work more on my project. 
## Status Update #2 (04/21)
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
