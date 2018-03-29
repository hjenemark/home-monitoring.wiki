# Welcome to the home-monitoring wiki!
The goal of this project is to present the state of a home through meassurable parameters on a website. 

A basic principle is to use the stuff that is already lying around. Don't go out and buy a specific sensor board, or a single board computer, or a radio if you already have that in a box collecting dust. 

That is why I will start out by describing the architecture that I have in mind, by breaking it down into general building blocks. Later I will fill in each block based on some design decisions, that I will list. If you have different ideas, constraints or the like, just use those. There's no one answer to this. Even the architecture can be adjusted to fit your needs.

## Architecture
So for the bigger picture there will be three main features of the system: The data gatherer and the data presenter - and the bits in between. Okay, maybe a bit too high level, but let me break it down. But first a bit about topology.

The topology of the system is going to be a star topology. One central hub collecting the data from all the leaf nodes connecting to the hub with only 1 hop. This means that all the leaf nodes has a direct link to the hub. With that said, on to the building blocks:

### The data gatherer
The data gatherer would be the leaf node comprising 3 things:
  1. A sensor of any kind depending on the thing you want to measure
  1. A compute-element to control the node
  1. A link end point to communicate with the hub.

### The data presenter
The data presenter is what is extracting the data from the central hub and presenting it to the user in the desired form.

### The bits in between
In the star topology this would be the central hub and that would do 3 things:
  1 Collecting the data from the leaf nodes
  1 Storing the data.
  1 Making the data available to the presenter.

So that is the main building blocks of the system. What you put in those blocks depends on various things - like the components you have available and the requirements or constraints you put on your system.