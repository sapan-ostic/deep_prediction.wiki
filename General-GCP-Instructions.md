Note: To access Jupyter Notebook & Tensorboard data remotely, you must change firewall permissions. Follow the [blog](https://towardsdatascience.com/running-jupyter-notebook-in-google-cloud-platform-in-15-min-61e16da34d52) for setup instructions.

### Git
config username and email id
```
git config --global user.name <user_name>
git config --global user.email <email_address>
``` 
Pull the updates from the repository
```
git pull origin master
``` 
Push your changes
```
git add -A
git commit -m "<your message>"
git push origin master
``` 

### Jupyter Notebook
Follow the instructions at [Blog](https://towardsdatascience.com/running-jupyter-notebook-in-google-cloud-platform-in-15-min-61e16da34d52) to change firewall permissions.

Create Configure file
`jupyter notebook --generate-config`

Edit using your favorite editor,
`vim ~/.jupyter/jupyter_notebook_config.py`

Add following lines to the file:
```
c = get_config()
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
c.NotebookApp.port = <Port Number>
```

Run Jupyter Notebook
`jupyter notebook --no-browser --port=<port number>`

To create jupyter notebook password:
```
$ jupyter notebook password
Enter password:  ****
Verify password: ****
[NotebookPasswordApp] Wrote hashed password to /Users/you/.jupyter/jupyter_notebook_config.json
```


### Tensorboard
```
pip show tensorboard
cd .local/lib/python3.7/site-packages/tensorboard/`
python main.py --logdir= <path/to/argoverse-forecasting>/lstm_logs/none --port=<port number> --bind_all
```

### Nohup
``` 
nohup <command> &
tail -f nohup.out
```



