# Drastic Tutorial

**DRASTIC** is Diverse Radio Astronomy Software Tools for Imaging and Calibration. It is collection of legacy and novel radio synthesis tools for imaging and calibration based on stimela. [Stimela](https://github.com/SpheMakh/Stimela) is a platform independent radio interferometry scripting framework based on [Docker](https://www.docker.com/) and [Python](https://www.python.org/). In this framework, radio interferometry related tasks such as data synthesis, calibration, imaging and data quality assessment are executed in Docker/Singularity containers.

Drastic provides an interface to such tools, allowing users to perform reduction task on the fly and produce pipelines without any programming experience.

Drastic comprise three jupyter-notebooks that users can interact with:\
drastic-add.ipynb - **Add**/**Remove** (or Run) a particular task (such as wclean)\
drastic-edit.ipynb - **Edit** (or Run) a particular task\
drastic-run.ipynb - **Run** all (or particular) task(s)

Note: A \<recipe\>.json file is generate or else for edit/run an existing one is used.\
i.e. You can add/remove/edit to a specific recipe file.
This is represents the pipeline (or all ran tasks) information, and it is this file that can be shared to another drastic user for reproducibility of results

Running jupyter-notebook servers (ensure that you run it in a screen session):\
$ cd Drastic/drastic\
$ jupyter-nbextension enable widgetsnbextension --py --sys-prefix\
$ screen -S drastic-server -dm jupyter-notebook --port 8885 --no-browser

If running on a remote machine, forward the port as follows:\
$ ssh -L 8885:localhost:8885 \<username\>@\<remote-machine\>