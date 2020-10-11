We're using a flake8 linter for our python project to make the code style more general and simple-to-read. That's why the linter is a required step in our CI flow.
So, to setup a linter, firstly you have to install it:
```bash
pip3 install flake8 flake8-dosctrings
```

Next, you have to go to settings of your IDE and setup a file watcher. You have to add a new watcher, specify a path to the flake8 binary (hint: in unix systems you may use the `which flake8` command to find a path to the binary), and set the next configuration:
- CLI arguments: `./backend --config=./backend/flake8.cfg`
- Working directory: `$Project root directory$`
- Output filter: `./$FILE_PATH$:$LINE$:$COLUMN$: $MESSAGE$` **(there is a mistake at screenshot's value)**
- Show console: `Never` **(there is a mistake at screenshot's value)**

In PyCharm it looks like this:
![linter config in pycharm](https://github.com/Semior001/semior001.github.io/raw/master/linter_conf.png)

Now, you have to see linter warnings in you code editor.