## Creating a recipe file and adding/removing new tasks.

After the notebook server is started, open drastic-add.ipynb to begin running task (or building pipeline).
1. **Execute** the first two cells, and you will end up with the following results: Then select your container technology of interest.

![Screenshot from 2019-08-29 10-33-45](https://user-images.githubusercontent.com/16665629/63924630-df0ae500-ca48-11e9-9883-8334333b81f1.png)

2. Click **configure** to set up the framework. Then type in the name of the recipe file where all the tasks will be added:

![Screenshot1](https://user-images.githubusercontent.com/16665629/63924658-ecc06a80-ca48-11e9-8b80-6cfc2f60ed18.png)

3. Click **load** to load all available tasks (a.k.a cabs):

![Screenshot from 2019-06-13 13-34-29](https://user-images.githubusercontent.com/16665629/59429962-3fdb3780-8de1-11e9-8387-f01846e191fc.png)

4. **Select** your task of interest that you will like to run or add to your pipeline (e.g. wsclean):

![Screenshot from 2019-06-13 13-34-48](https://user-images.githubusercontent.com/16665629/59429968-42d62800-8de1-11e9-9ac9-704a15cd9ff0.png)

5. Start adding **parameter** values (Note that some sensible defaults are provided):

![Screenshot from 2019-06-13 13-35-15](https://user-images.githubusercontent.com/16665629/59429971-47024580-8de1-11e9-9efe-cfd0d6ccc943.png)

6. Once you are satisfied with the parameter values, click on **Add** to add the task to the recipe file (Note you can also provide the number of the task representing the order of execution, otherwise it will be appended at the end of what already exist in the pipeline. The rest will be adjested accordingly). Furthermore if at this point you are satisfied with all the tasks added click **run-all**, otherwise repeat 3 - 6:

![Screenshot from 2019-06-13 13-35-35](https://user-images.githubusercontent.com/16665629/59429974-49649f80-8de1-11e9-98ea-2dd760e5ca50.png)

7. If you want to remove a specific task from the existing pipeline, **select** it and click **remove**.

![Screenshot from 2019-06-13 13-36-35](https://user-images.githubusercontent.com/16665629/59429980-4cf82680-8de1-11e9-8a87-d669702375f8.png)

### Note: All products will be in directory **output**.