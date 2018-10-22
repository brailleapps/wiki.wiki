Dotify is organized in four layers:
- Presentation layer
- Framework layer
- Services layer
- Utilities layer

All layers are allowed to use any lower layer in this stack.

![https://docs.google.com/drawings/d/e/2PACX-1vR70IrmJYH7rLFtu5xdAQ0a0KcIDffIGPa0jPbKnn8YbAlUbe9vCvi8DA6EtyKuQPM_T0BydH5Axqn6/pub?w=465&h=610&dummy=.jpg](https://docs.google.com/drawings/d/e/2PACX-1vR70IrmJYH7rLFtu5xdAQ0a0KcIDffIGPa0jPbKnn8YbAlUbe9vCvi8DA6EtyKuQPM_T0BydH5Axqn6/pub?w=465&h=610&dummy=.jpg)

Figure: Summary of the layers in Dotify.

## Presentation layer
This layer is concerned with user interactions.

## Framework layer
This layer aggregates pieces from the lower layers into higher level functionality.

## Services layer
This layer provides the APIs and the concrete implementations of these APIs (through service discovery).

## Utilities layer
This layer provides fundamental, and completely independent, functionality. Components in this layer doesn't have any dependencies to other components.