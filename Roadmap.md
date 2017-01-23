There are several threads in this project that have some overlap but can partially be handled in parallel. The big threads I see are:

  1. Achieve a transformationally invariant DeSTIN architecture using InfoGAN so that the Pattern Miner can extract meaningful stuff from the states of the network.
    - Optimization should stop here if we are in a state where have proper, disentangled nice representations of the input data that are at least theoretically usable for pattern mining! Later tweaking and adjustment should be done in parallel with tweaking OC stuff.
    - This is partially a research project with achievable/publishable milestones seperate from the whole project.
    - Test datasets can include initially MNIST, and later [SVHN](http://ufldl.stanford.edu/housenumbers/), possibly more open ended robot vision datasets later on.

  2. Binding of NN to OC according to [Wiki](http://wiki.opencog.org/w/Interfacing_Between_OpenCog_and_Deep_Neural_Nets_for_Vision_Processing)
    - Here we should decide on the communication layer between these different components (ROS, ZeroMQ, ...) and work towards formalizing this completely first.
    - Secondly this splits into two threads that can be implemented in parallel:
      1. Persistent NN daemon (The daemon should be able to run and continously update the network from a specific input stream of data.)
      2. Making OpenCog ready for communication and implementing the structures described in the Wiki.
        - SpaceMap
        - Main Atomspace, and PerceptionHistory AtomSpace
        - Possibly visualization tools for debugging then and later on.

  3. Pattern Mining and beyond
    - Here we can start to use the system as a whole to experiment and achieve interesting results.
    - Possible datasets are open ended robot vision sets or stuff mined from Youtube like Dashcam or train footage.
    - ???

The 'ae-destin' project as it stands now is *mostly* ready for conversion into a persistent agent. We can fill in a mock-network layout for now that does semi-useful stuff without paying attention to invariances, etc. This would allow the bindings to OpenCog to be developed in parallel with tuning the network for proper pattern recognition.

While I would love to learn more about OC I think it maybe makes sense for me to formalize the communication layer, implement the persistent NN daemon while Yenat will handle the OC side of things. Persistent agent shouldn't take a very long time so my hope would be to switch over to InfoGAN stuff partway through that process. As soon as stage 3 is achieved I will have to get to know OC better anyway! :) 
