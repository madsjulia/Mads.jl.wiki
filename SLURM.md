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

@time Mads.saltelli(md, N=100)
@time Mads.saltelliparallel(md, 10, N=10)
```