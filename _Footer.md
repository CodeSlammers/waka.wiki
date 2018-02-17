These were some basic things to be known before we go any further.<br>
Now moving on with the **steps**,<br>
* At first, we opened the **Gitbash terminal** and typed
`git clone https://github.com/CodeSlammers/python-base.git my_project` <br>(This step made a copy of the repository in our computer.)<br>
* We then, opened **Xamp** and started **Apache** and **MySQL**.<br>

* We opened the **cmd** prompt and typed `cd my project` (Enter)<br>(In next line, we typed)`python -m pip install – r requirements.txt`<br>(The first step opens the cloned repository and the second installs the dependencies such as *flask*(web framework written in Python) and *SQlAlchemy* associates user defined classes and databases)<br>
* We then, opened **Pycharm** and opened the same project.<br> 
* After that, we opened `localhost/phpmyadmin` and created a *database*.<br> 
* Then on a new browser tab, going to http://localhost:5000/app, we opened the default page.<br>
* One thing to be noted is that we start the **Apache** and **MySQl** to record the changes we make in the file otherwise the route(URL) shows the content even without starting them.<br>
* The route are assigned in the `home.py` page under *frontend* section of the *repository*.<br>
* In order to get started with making the page , we should click the __template > create new HTML file__.<br> That will give us a new page.<br> 
* Then inorder to view it on the browser, (like I wrote earlier) we have to go to the **home.py** of *frond end* and write the following instruction<br>
                              **@frontend_app.route(‘/samplepage123’)              
                              def sample():<br>
                return render_template(‘sample_page.html’)**<br>
**Here** the `(/samplepage123)` is the **route** which will lead us to the page `(‘sample_page.html’)` and **controller** is the whole **URL**.