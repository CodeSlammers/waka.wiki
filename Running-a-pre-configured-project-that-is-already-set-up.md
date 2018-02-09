If you have downloaded all the necessary softwares, configured the database and installed all Python dependencies, you'll encounter no more hassles. From now on, the instructions are pretty straightforward.

You'll need to run the following things: the MySQL server, the Python web server, and an IDE/Text Editor. 

Follow these instructions:
1. Start PyCharm. This is your IDE.
2. Launch XAMPP Control Panel and start "Apache" and "MySQL". This will start MySQL server
> For macOS: If you installed MySQL using `homebrew`, run `brew services start mysql` instead. Otherwise, find a way to start MySQL server.
3. Start `cmd.exe` (Windows) or Terminal (macOS/Linux) and navigate to your project (usually it's done using `cd my_project`).
4. Run `python main.py`. This will start the Python web server. 
> If you get a "no command named `python` found" error, you likely haven't added Python to path. Follow the instructions in [this page](Adding-programs-to-path).
5. If all is well, the site will start at `http://localhost:5000/app