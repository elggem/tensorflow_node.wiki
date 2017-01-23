This note (written by Ben Goertzel) gives a sketch of the “DeSTIN with autoencoders” structure. For refrences regarding DeSTIN and it's interface to PLN/OpenCog see [here](references).

The high-level goal (aka hope) of this architecture is to deliver high accuracy along with referential transparency (ability to understand the internal representations of the network, both for humans and for AI’s like OpenCog’s pattern miner).

I will describe the architecture here for 2D image processing, but the basic idea is the same for 3D video processing or 3D depth map processing or 4D video depth map processing.

Consider a multilayer architecture where the “nodes” on each layer refer to square regions of the image:

  - Layer 1, each node refers to a 4x4 square
  - Layer 2, each node refers to an 8x8 square
  - Layer 3, each node refers to a 16x16 square
  - Etc.

It’s generally better if the squares can overlap, so that e.g. on Layer 2 the stride is 4, on layer 3 the stride is 8, etc.

Each node on each layer above 1 has 4 child nodes, on the layer below.

Each node has an autoencoder associated with it.   The input vector to this autoencoder consists of

  - Concatenation of the output activation vectors of the autoencoders associated with the node’s children
  - Potentially, additional inputs (e.g. the output activation vector of the parent; some inputs obtained by traditional CNN style filters applied to the layer below; some inputs from cognitive processes outside the neural network…)

The autoencoders should be trained unsupervised. If the “parent activation” is used as part of the input then they would need to be trained repeatedly on the same inputs.

The simplest way to achieve translation and scale invariance is to feed shifted and rescaled versions of each input image to the network.  Rotation invariance can be handled similarly. (An alternative for scale invariance would be to train only one autoencoder on each layer, using all the different nodes on that layer within the training run.)

By the “state” of a node in the network at a certain point in time, generally one means the activations of the output neurons of the autoencoder network associated with that node.   Generally, to do supervised learning with this network, one would take the states of all the nodes of the network (perhaps omitting the bottom few layers), and use these as input to another neural network or an SVM, which is then trained using supervised learning.

For dealing with 3D data or videos, the design is the same, but the nodes refer to cubes or hypercubes rather than squares.

Parameter tuning will be nontrivial as always.  For instance what should the dimensionality of the output vectors of the autoencoders be?  16 would be my first guess.

