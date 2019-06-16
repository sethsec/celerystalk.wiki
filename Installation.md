## Install/Setup

**At this time you must install and run celerystalk as root**  

Kali: 

```
# git clone https://github.com/sethsec/celerystalk.git
# cd celerystalk/setup
# ./install.sh
# cd ..
# ./celerystalk -h
```

### Need to start over/Reset?

The following command will :
* Remove all .pyc files
* Wipe the celerystalk database
* Remove any jobs still in the Redis queue
* Restart celery. 


```
# ./celerystalk admin reset
```
