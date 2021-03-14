```bash
mpirun --map-by node --report-bindings -mca btl vader,tcp,openib,self -mca btl_tcp_if_include enp175s0f0 --mca btl_openib_allow_ib 1 --hostfile nodes --bind-to core --bind-to socket -np 16
```