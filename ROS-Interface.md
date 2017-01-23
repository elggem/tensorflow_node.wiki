To facilitate communication between a persistent DeSTIN daemon and OC we are going to publish it's states via ROS. These topics will be consumed by a ROS node on the OpenCog side that handles integration of this data into the Atomspace according to [this](http://wiki.opencog.org/w/Interfacing_Between_OpenCog_and_Deep_Neural_Nets_for_Vision_Processing). 

This document describes the ROS topics DeSTIN will publish for consumption in OpenCog.

## Timing

The NN will publish it's states in a frequency that might be higher than what is being streamed into the Atomspace. However, ROS has the [capability of synchronizing time between multiple sources](http://wiki.ros.org/message_filters#Example_.28Python.29-1) and specifying the frequency.

## Parameters

Configuration of the network, like layout and training levels can later be set via the ROS parameter server. This means these parameters can be controlled from within OpenCog depending on many factors. For the initial sprint parameters will be set according to a configuration file or a pickled set of model variables.

## Message types

It makes sense to define a custom ROS message type for the state of a DeSTIN node. There's two ways to go here: A custom message definition for each type of node (autoencoder, clustering, InfoGAN, ...) or one general purpose 'DestinNode'-message type. For now we are going to define a single message type with a 'type' label that specifies the type of network used.

    # DestinNodeState.msg
    Header header
    string id                   # might be 'ae-e239j0-1-3-2'
    string type                 # might be 'autoencoder'
    string[] input_nodes        # topics f. nodes used for input (layer0 empty)
    string[] output_nodes       # topics f. nodes that use this node's output
    Float32MultiArray state     # describes both dimension and values

This message can be used for debugging and persisting the network via an external process. The parameters (such as weights) will only be calculated and serialized when this topic is subscribed to.

    # DestinNodeParameters.msg
    Header header
    string id
    string type
    Float32MultiArray parameters

In addition the status of the network is published per timestep with this message type:

    # DestinStatus.msg
    Header header
    string id                   # might be 'chest_camera'
    bool running
    bool learning
    string[] nodes              # list of topics for all nodes

## Published Topics

The messages can be published layer-by-layer:

    /destin/chest_camera/status                 # camera identifier
                        /nodes 
                              /0                # layer 0
                                /0_0/state      # node at coordinates x0 y0
                                /0_0/params     # node at coordinates x0 y0
                                /0_1/state      # ...
                                /0_1/params
                                ...
                              /1                # layer 1
                                /0_0/...        # ...
                                /0_1/...
                                ...
                              ...

Or according to the DeSTIN tree structure:

    /destin/chest_camera/status
     /nodes
       /0/state
         /params
         /children
                  /1/state
                    /...
                  /2/state
                    /...

## Subscribed Topics

In addition to publishing it's internal network to ROS, DeSTIN will also subscribe to an Image topic based on a configuration file. Here it is possible to feed in live webcam data or some data stored to disk. DeSTIN has a configurable internal input resolution that this data gets scaled to before processing.

## Adding new features to DeSTIN

At a later stage we are going to stream new features from OC into the neural network architecture. This is going to be facilitated by a service the NN provides to which OC can send a request ("add a new feature"). OC should then publish the feature on a new topic to which the NN subscribes..

This, however is a feature we can implement in a later stage after streaming to AS and pattern mining are working. Probably we are going to have a better idea how this might work at that point!