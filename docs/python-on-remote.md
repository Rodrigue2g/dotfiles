# Copy and run a Python project on a remote host

Copy your python file:
```bash
scp script.py user@host:~/
```
Or copy an entire project:
```bash
rsync -av \
--exclude='.venv/' \
--exclude='__pycache__/' \
--exclude='.git/' \
./path-to/local-project/ user@host:~/project/
```

Then connect to the server:
```bash
ssh user@host
```
If Python or venv is missing, run sudo `apt install python3 python3-venv` first.

```bash
cd ~/project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python script.py
```

Once that works, you can attach it to a tmux session to keep it running:

Start a `tmux` session on the server:
```bash
tmux new -s python-job
```

Inside the session, run:
```bash
cd ~/project
source .venv/bin/activate
python script.py
```

Press **Ctrl+B**, then **D** to detach. After reconnecting over SSH, run `tmux attach -t python-job` to return to the session.

To close the session and stop the script running inside it:
```
tmux kill-session -t python-job
```
