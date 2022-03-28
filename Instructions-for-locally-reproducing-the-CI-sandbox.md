```
git clone https://github.com/JuliaCI/rootfs-images.git
cd rootfs-images
julia --project -e 'import Pkg; Pkg.instantiate()'
julia --project test_rootfs.jl --treehash $ROOTFS_TREEHASH --url $ROOTFS_URL
```

You get the values of `ROOTFS_URL` and `ROOTFS_TREEHASH` by looking at the [`pipeline.yaml`](https://github.com/rr-debugger/rr/blob/master/.buildkite/pipeline.yml#L12) file.

Note: if you are looking at the CI run for a PR, you should get the `ROOTFS_URL` and `ROOTFS_TREEHASH` values from the `pipeline.yaml` on the PR branch (instead of the `master` branch).

For more details, see the [rootfs-images](https://github.com/JuliaCI/rootfs-images) repository.