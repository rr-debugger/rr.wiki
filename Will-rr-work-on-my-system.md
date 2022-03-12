This question mostly pertains to Virtual Machines rather than real hardware. To check if it's supposed to work execute:

```
 $ perf stat -e br_inst_retired.conditional true

 Performance counter stats for 'true':

            95,027      br_inst_retired.conditional

       0.003255114 seconds time elapsed

       0.003127000 seconds user
       0.000000000 seconds sys
```

Check that `br_inst_retired.conditional` value is not zero in the output.

Note:

On newer systems you might get an error that says that there is an event syntax error and that `br_inst_retired.conditional` does not exist. If that occurs, try:

```
 $ perf stat -e br_inst_retired.cond true
```

(You will also likely have to change your `kernel.perf_event_paranoid` setting to 1. That is documented on the [Building-And-Installing](https://github.com/rr-debugger/rr/wiki/Building-And-Installing) page)
