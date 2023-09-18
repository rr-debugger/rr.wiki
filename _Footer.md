For a pretty long time, using gdb, i could not find the heap-buffer-overflow problem under the address sanitizer. Using rr allowed me to roll back in time to the moment the memory was allocated and quickly isolate the problem, since all addresses remained unchanged. Thank you very much for this wonderful tool.

-- @antamel (Anton Melnikov)