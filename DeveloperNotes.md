# Developer Notes
> Additional stuff for contributors not covered elsewhere

## Poetry

We use a combination of poetry and pip to maintain the package dependencies of the project. Please make sure to upgrade to the latest version of pip (at least or greater than version 22.1) to ensure support of developing geowrangler using an editable install. Follow the instructions in the [README](https://github.com/thinkingmachines/geowrangler/blob/master/README.md) and [CONTRIBUTING](https://github.com/thinkingmachines/geowrangler/blob/master/CONTRIBUTING.md) documents to setup a local development environment.

## Jupyter Notebooks

One of the things that make geowrangler different from other geospatial packages (or even other projects) is its use of [nbdev](https://nbdev.fast.ai) which makes it possible to develop python packages alongside their documentation using Jupyter notebooks See the section on the [Documentation site below](#the-documentation-site). 

* It also makes it possible to use notebooks as tests by running them from top to bottom. This is in addition to tests written using `pytest` located in the `tests` folder. See the section on [Notebook Tests below](#notebook-tests).

* All the module code in geowrangler is built from Jupyter notebooks residing in the `notebooks` folder. However, not all notebooks in the `notebooks` folder contribute a code module for geowrangler. Some of these other notebooks are tutorials or provide an overview of the geowrangler project
   - The _implementation_ notebooks have a 'XX_<module_name>.ipynb' format, where `XX` is an arbitrary (can be repeating) number 
   - The _tutorial_ notebooks have a 'tutorial.<module-name>.ipynb' format, and are usually show in the documentation side bar under the _Tutorials_ section.
   - The _overview_ notebook name 'index.ipynb' is the notebook that becomes the overview (_index.html_) page in the documentation site.

* To extract the code from _implementation_ notebooks into the module code residing the `geowrangler` folder, run `poetry run nbdev_build_lib`. If the module code is already existing, it is overwritten by the latest copy of the notebook. However, if the notebook was deleted, the module code for that deleted notebook is not automatically deleted -- it must be manually deleted. 

This creates the possibility of creating module code directly (without a matching notebook) if need be (and as long as no notebook tags the same module in their `default_exp` comment) 

* The _tutorial_ notebooks are an important component of geowrangler's documentation -- along with the reference documentation, they provide examples as to how the geowrangler modules can be used in wrangling with geospatial data.

## Open in Colab

* We also want to encourage exploration of the geowrangler package by providing an `Open in Colab` button for all the jupyter notebooks (especially the tutorials).
   - This will automatically load the notebook from the github repo into Colab using a simple conversion recipe: for any url in the github repo pointing to a notebook (e.g. [`https://github.com/thinkingmachines/geowrangler/blob/master/notebooks/index.ipynb`](https://github.com/thinkingmachines/geowrangler/blob/master/notebooks/index.ipynb)) just replace the `https://` part with `https://colab.research.google.com/` and remove the `.com/`   (e.g.  [`https://colab.research.google.com/github/thinkingmachines/geowrangler/blob/master/notebooks/index.ipynb`](https://colab.research.google.com/github/thinkingmachines/geowrangler/blob/master/notebooks/index.ipynb))
   > Note: we are in the process of automating the generation of the Run in Colab button for each page instead of having to specify it manually in the markdown of each notebook. 

   - To make the notebook runnable in Colab, there has to be some additional steps taken, such as doing a `pip install` of the `geowrangler` package. 
      * We also need to make sure to run these extra steps only in the context of running the notebook in Colab. This is done by bash test expression `[ -e /content ]` which assumes that only in the _Colab_ environment is there a root directory folder named _content_. So to add a bash command like `pip install <my-package>` in Colab, we add a `! [ -e /content] && pip install <my-package>` which checks if there is a directory `/content/` and executes the `pip install` only if it finds it.
   > Note: we will also be cleaning up this process by providing a method that will prepare all the necessary installations to enable geowrangler to run in Colab, but it will be initially commented out (so that if the users are running it on colab, they have the option to uncomment the line and run the command)

## Sample Tutorial Datasets

* Another way to encourage exploration is by providing sample datasets (usually `.geojson` files) for the tutorials. In the repository, these sample datasets are stored the `data` directory. So if we clone the repo, there is a `../data` directory (relative to the `notebooks` directory where the tutorial and implementation notebooks reside). 
   - If the notebooks were copied and loaded individually in a jupyter environment (like in Colab), the `../data` directory might not been created and the datasets may also not have been downloaded. Another check in the tutorial notebooks is added to see if the datasets in the `../data` directory have already been downloaded (and downloads them if they haven't been downloaded yet). 


## Notebook Tests

* `# no_test` and `# slow`  - are comment annotations placed on notebook cells so that we can run `nbdev_test_nbs` quickly.
   - `no_test` cells that run code that are not part of tests -- for example, download sample data from github to your local machine.
   - `slow` cells that run tests but are slow -- in order to run them, you have to explicitly invoke `nbdev_test_nbs --flags slow`

## Code Formatting, Linting and other standards

* The geowrangler project tries to maintain the highest of standards of quality, both in the documentation and project's coding standards. As such we have implemented code quality checks and formatting standards to which all contributors must adhere to:
   - black
   - isort
   - flake8

* These standards apply to both code in the notebooks as well as the geowrangler module code that is automatically generated from the notebooks included in the package.These standards are enforced by the use of the pre-commit and nbqa packages and ensures that any code (or notebook) must pass the standards before being allowed to be committed to the project repo.  
   - the checking as well as the reformatting can be triggered manually by running the following command:
   ```
   poetry run pre-commit run -a
   ```

* However, as the current version of nbdev doesn't support the generation of black compliant code, the project uses a [fork of the nbdev project](https://github.com/butchland/nbdev/tree/add-black-format) (maintained by one of geowrangler's maintainers) that allows it to do so. 
> Note: the [next version of nbdev](https://nbprocess.fast.ai) (to be released end of July 2022) will support black formatting out of the box and remove the requirement to maintain the fork.
   - The rationale for making nbdev support black compliance is so that we can run the `nbdev_diff_nbs` command, which checks if the module code is in sync with notebook code it was sourced from and will output the diff if they are not in sync. 
   - In the future, we might make this an automated check to make sure that the notebook code and module code are always in sync.

## Unit tests

* As mentioned earlier, the geowrangler maintains a set of unit tests in the `tests` folder. We also check that our unit tests cover at least 80 percent of the module code and highly encourage the contributors to maintain it as close as possible to 100 percent code coverage. To check if the unit tests are passing and that test coverage is at least 80 percent, run the following command:
```
poetry run pytest --cov --cov-config=.coveragerc --cov-fail-under=80 -n auto --cov-report=html
```
This will not only check if the tests are passing and if the code coverage is greater than 80 percent, but will also show which lines of code have not been executed during the test run in the folder `htmlcov`.

## CI/CD Pipelines

* The project also has several automated CI/CD pipelines enabled (see the `.github/workflows` folder):
   - `pre-commit.yml` which checks if code being merged to master passes the formatting (black,isort,flake8) standards for both the module and notebook code
   - `pytest.yml` which if the code being merged to master has passing unit tests and a code coverage greater than 80 percent
   - `firebase-hosting-pull-request.yml` which creates a preview version of the documentation site upon the creation of a pull request. This makes easy to check that the features being added or updated in the pull request match the proposed documentation (as well as allowing for visual checks to make sure the updated documentation is up to snuff)
   - `firebase-hosting-merge.yml` which creates the final version of the documentation and publishes it to geowrangler's documentation site (currently [geowrangler.web.app](https://geowrangler.web.app))

## The Documentation site

* Providing good and updated documentation is a top priority for the geowrangler project and is one of the primary reasons why we adopted nbdev -- in our workflow, the same implementation notebooks that generate geowrangler's modules are also the same notebooks that generate the reference documentation. This means that all the classes, methods and parameters in geowrangler's  are easily kept in sync with the documentation. 

This also has the benefit of enabling the all the tutorials and reference docs to be "executable" and (along with the Run on Colab button) significantly lowers the barrier to exploring geowrangler's modules.

* Since the documentation is generated from the notebooks anyway, the geowrangler project has been setup so that the generated pages are *NOT* checked into the repository (contrary to the typical nbdev project practice). Instead, the `firebase-hosting-merge` pipeline discussed above in the [CI/CD Pipelines](#cicd-pipelines) section automatically generates the documentation site. Only the files in the `docs` folders that have been overridden (e.g. `_config.yaml`, `sidebar.json` etc) are checked in to the repository. If you wish to view the documentation site locally, follow the instructions in the README section.

