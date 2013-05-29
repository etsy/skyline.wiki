1. Install all of the following Python packages with pip:

* redis
* hiredis
* numpy
* statsmodels
* python-daemon
* msgpack
* statsmodels
* flask
* patsy

1a. You may have trouble with SciPy. If you're on a Mac, try:

* sudo port install gcc48
* sudo ln -s /opt/local/bin/gfortran-mp-4.8 /opt/local/bin/gfortran
* sudo pip install scipy

2. Download the latest Redis release

3. Tweak the settings

* Default logs are set to /var/log/skyline. Make this directory, or change the setting.
* Default pids are set to /var/log/skyline/pids. Make this directory, or change the setting.
* Default Redis logfile is set to /var/log/redis. Make this directory, or change the setting.
* Default Redis data is set to flush to /mnt/data. Make this directory, or change the setting.

4. Start 'er up

* `cd skyline/bin`
* `sudo redis-server redis.conf`
* `sudo ./horizon.d start`
* `sudo ./skyline.d start`
* `sudo ./webapp.d start`

5. Check the log files to ensure things are running.

### Gotchas
* If you already have a Redis instance running, it's recommended to kill it and restart using the configuration settings provided in redis.conf
* Default unix socket is set to /tmp/redis.sock. Make sure Redis has permissions to write - try `sudo redis-server redis.conf`

### Hey! Nothing's happening!
Of course not. You've got no data! For a quick and easy test seeder, run `python tests/data-seed.py`. For real data, you have some options - see [Data Flows](wiki/Data%20Flows)