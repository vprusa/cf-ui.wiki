# cf-ui automation

## Uploading test records

Pros:
- we have record of what was happening with UI of MIQ after

Cons:
- it takes time amount equivalent to sum of sequence of events happening in UI at least, maximum time may be much longer when it comes to failing tests..
    - parallel thread/subprocess programming


## Triggered by PR

1. triggered build when PR / new commit

rerun tests for PR:
```
ok to test
test this please
```

```
test this please
```

TODO:
 - distinguish passed vs failing tests vs error in tests to record file name..
      - problem with ending test recording in case of errors
 - start recording in smaller scope (g.e. use in fixtures for methods not for whole test file)

## Storing script and automation files

Scripts stored in:
```
/scripts/automation
```

Python scripts used in automation bash scripts:
 - ```from common.Flv2Gif import convertFlv2Gif()```

