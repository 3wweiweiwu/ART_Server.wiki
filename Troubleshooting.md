# Abnormal Slow-down
## Symptom
* System get slow down without code change
* The Internet download/upload is normal on the server
* The service is running fine after reboot the server, after a while, the service slow down significantly and all of the http call takes longer and longer to finish
* All the machine in QA lab have a super unstable internet connection
## Conclusion
* Unstable network in one of the file server slow everything down.
## Troubleshooting Log
* Run service on VSCODE with 1 thread
* Observe the log and identify some time-consuming call
* After troubleshooting, realize that a download call cause slow down
* After troubleshoot the download content, it points to a machine in QA lab, and that machine's network connectivity has been slow for days
* After change the content path to another location, the problem resolved