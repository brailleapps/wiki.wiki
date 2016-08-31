Dotify has been successfully integrated with Pipeline 2 in several scripts.

There are two main approaches to this integration. One is basically to run Dotify as it is by calling the surface level of the APIs. This solution allows for extension via all of the existing interfaces provided by the API. This is the blue path in the image below.

Another approach is to use smaller parts of Dotify individually and to do more extensive pre- and post-processing within the Daisy Pipeline 2. This is orange path in the image below. 

![https://docs.google.com/drawings/d/1RuVUtkC2kpN4hsLYvbnY9k2QZ3QoEkgwJ_1LlO9Fv1k/pub?w=1110&h=527&dummy=.jpg](https://docs.google.com/drawings/d/1RuVUtkC2kpN4hsLYvbnY9k2QZ3QoEkgwJ_1LlO9Fv1k/pub?w=1110&h=527&dummy=.jpg)

The second approach misses the opportunity to make a strong independent framework for braille formatting and translation and is ultimately tied to the Pipeline 2 framework.