# Get PyCharm

I highly recommend [PyCharm](https://www.jetbrains.com/pycharm/) as IDE. As a student you can get an academic license for the professional version for free. Use version 2022.1.4, because last time I checked there is some bug in later versions that makes working with ros difficult.

## Setup PyCharm with a ROS workspace

1. Source your workspace.
2. Start PyCharm from the same terminal, otherwise it won't find ROS packages.
3. When you first start PyCharm, don't create a new project, but open your existing workspace, e.g., `~/giskardpy_ws`.
4. In settings → project: <folder you selected earlier> → project interpreter, you have to select the python version that is used by ROS. That should be Python 3.8 for ROS noetic (/usr/bin/python3.8).
5. If everything went right, you should be able to `import rospy` in PyCharm's python console.
6. If you have custom messages, like we have in giskardpy, you need to mark the dist-packages as source. Since this folder contains a giskardpy folder, you need to exclude it to avoid name conflicts 

<img src="https://user-images.githubusercontent.com/4130471/202163231-6535d139-981a-4bba-ab9c-46074e2ee224.png" width="49%">
<img src="https://user-images.githubusercontent.com/4130471/202165609-315fb7ce-7485-422d-9cf6-b4418d483481.png" width="49%">

7. Mark your src folders as source root. You have to do this for all of the python packages in your workspace. 

![giskardpy_source-root_final](https://user-images.githubusercontent.com/4130471/202166462-8fe5e2d2-fa51-4856-a865-dde42d156333.png)

8. Go into `Settings→Tools→Python Integrated Tools` and set testing to `pytest`.
9. On the top right, click on the run drop down menu, click `Edit Configurations…`, on the bottom of the new window click `Edit configuration` templates, go to Python Tests/pytest, add `-s` to Additional Arguments, to make PyCharm print console outputs while running tests


