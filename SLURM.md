```
info("Start ...")
include(joinpath(Pkg.dir("Mads"), "src/MadsParallel.jl"))
info("Set processors")
setprocs(ntasks_per_node=1)
@everywhere display(ENV["PATH"])

info("import Mads ...")
import Mads
println("set")
Mads.quietoff()
println("set")

@show nprocs()

@everywhere workingdir = remotecall_fetch(1, ()->pwd())
@everywhere cd(workingdir)

md = Mads.loadmadsfile(Pkg.dir("Mads") * "/examples/tests/test-sobol.mads")

@time Mads.saltelli(md, N=400) # 400 forward runs
@time Mads.saltelliparallel(md, 4, N=100) # 100 forward runs on 4 nodes 
```