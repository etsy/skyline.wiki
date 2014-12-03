### Contents:
* [Getting Data Into Skyline](wiki/Getting-Data-Into-Skyline)  
* [Horizon agent](wiki/Horizon)  
* [Analyzer agent](wiki/Analyzer)  
* [Redis integration](wiki/Redis-Integration)  
* [Tuning tips](wiki/Tuning-tips)  
* [Chef Cookbooks and Installation Tips](wiki/Chef-Cookbooks-and-Installation-Tips)
* [Debian and Vagrant Installation Tips](wiki/Debian-and-Vagrant-Installation-Tips)
* [Puppet module and Installation Tips](wiki/Puppet-Modules-and-Installation-Tips)

### Overview:

Skyline is a real time anomaly detection system. It was built to enable passive monitoring of hundreds of thousands of metrics, without the need to configure a model/thresholds for each one, as you might do with Nagios. It consists of two services: the [Horizon agent](wiki/Horizon), and the [Analyzer agent](wiki/Analyzer). Horizon is responsible for listening for new datapoints and keeping the timeseries clean and up-to-date in Redis, and the Analyzer is responsible for analyzing every metric for anomalies.