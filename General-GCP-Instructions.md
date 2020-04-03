# General GCP Instructions

Note: To access Jupyter Notebook & Tensorboard data remotely, you must change firewall permissions. Follow the [blog](https://towardsdatascience.com/running-jupyter-notebook-in-google-cloud-platform-in-15-min-61e16da34d52) for setup instructions.

### Jupyter Notebook
`jupyter notebook --no-browser --port=<port number>`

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



