1. decide on cls_zlog v1 vs v{2,3}
    * v{2,3} has better performance (bluestore may shrink the gap)
    * v1 is simpler and well tested
    * v{2,3} changes protocol and introduces research questions

# Option 1: cls_zlog v1

1. Clean-up and review cls_zlog
2. Create documentation for this
2. Build packages for cls_zlog_client
3. Single-client append optimization
3. Harden the zlog backend abstraction layer
    1. default version for clz_zlog v1 backend
    2. cls_zlog v{2,3} backends
    3. rocksdb development-mode backend

# Option 2: cls_zlog v{2,3}

This option is more speculative. The v2 of cls_zlog is implemented for the most common cases, but there are various parts of the zlog protocol used in recovery that need to be worked through to make sure they are correct.

# Common to both options

* Sequencer fail-over
