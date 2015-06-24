# Errors
## `common.djangoapps.terrain.stubs.test_youtube_stub`
Test uses discontinued v2 of Google YouTube API
Test code needs to be updated.  Also, you have to be running the stub server, which you do with
```
$ cd common/djangoapps/terrain
$ python -m stubs.start youtube 8031
```
(just to run the tests, you don't have to do the port-forwarding as indicated in `common/djangoapps/terrain/stubs/youtube.py`

# Failures
## `lms.djangoapps.courseware.tests.test_submitting_problems.ProblemWithUploadedFilesTest.test_three_files`
Relies on envs/test.py settings file setting of XQUEUE_INTERFACE, which points to an url of `http://sandbox-xqueue.edx.org`.  I get a 404 browsing to it and unknown host `ping`ing it.

## `lms.djangoapps.courseware.tests.test_submitting_problems.TestCourseGrader.test_submission_late`
Test relies on `lms.djangoapps.courseware.tests.test_submitting_problems.TestSubmittingProblems` whose `modx_url` method calls the `xblock_handler` with a bunch of kwargs that don't seem relevant to that view method, `cms.djangoapps.contentstore.views.item.xblock_handler`.

...
(June 24, 2015) I stopped here having done enough investigation to see that there are a number of issues with the tests for named-release/birch from which we forked edx-platform-for-isc. 



