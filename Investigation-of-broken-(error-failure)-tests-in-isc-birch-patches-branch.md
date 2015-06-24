# Errors
## `common.djangoapps.terrain.stubs.test_youtube_stub`
Test uses discontinued v2 of Google YouTube API
Test code needs to be updated.  Also, you have to be running the stub server, which you do with
```
$ cd common/djangoapps/terrain
$ python -m stubs.start youtube 8031
```
(just to run the tests, you don't have to do the port-forwarding as indicated in `common/djangoapps/terrain/stubs/youtube.py`

