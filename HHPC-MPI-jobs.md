Sometimes a quick and easy way to prototype a parallel algorithm is with [MPI] and Python libraries like [mpi4py].  Once you've got a prototype up and running on a single node, next you might want to run on several nodes.  One route is to use HHPC.  (Another is to use [StarCluster](http://star.mit.edu/cluster/) to [launch an EC2 cluster](http://mpitutorial.com/launching-an-amazon-ec2-mpi-cluster/).)

[MPI]: http://en.wikipedia.org/wiki/Message_Passing_Interface
[mpi4py]: http://mpi4py.scipy.org/