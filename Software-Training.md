_Welcome to software training!_ This page contains materials that we will use to train you with the fundamentals of C++, ROS 2, and robotics theory. We'll start out with some theory, and move into more hands-on training.

### What is ROS?

ROS stands for _Robot Operating System_. However, contrary to the name, ROS is **not** an operating system! Rather, it is a set of software libraries, developer tools, and introspection utilities that help us build robust robot applications.

Perhaps the most important thing that ROS gives us is the ability to organize our software into a group of "subsystems" called _nodes_ that send and receive data between themselves (called **messages**). According to the ROS documentation, nodes serve a _singular, modular purpose._ For example, publishing camera data or sending command velocities to firmware.

> You've probably noticed something. We have nodes that send/receive messages between themselves. We can say that two nodes that communicate with each other have an edge between them. So that means ROS is structured like a graph! You'll likely hear this terminology a lot.

Consider the following image. ROS is comprised of a bunch of nodes that **communicate and process** data in real time. We'll go over what "topics" and "services" are next.

<p align="center">
  <img src="https://docs.ros.org/en/humble/_images/Nodes-TopicandService.gif" alt="ROS Graph"/>
</p>

#### What is a topic?

A _topic_ acts as a "mailbox" for nodes to exchange messages. A node can read from and write to any number of topics. When a node reads from a topic, we say that it _subscribes to_ that topic. When a node writes to a topic, we say that it _publishes to_ that topic.

<p align="center">
  <img src="https://docs.ros.org/en/humble/_images/Topic-MultiplePublisherandMultipleSubscriber.gif" alt="ROS Topics"/>
</p>

Let's use an (imperfect) analogy to understand this. You can think of radio transmitters as _nodes_, and radio frequencies as _topics_. Just like how a radio transmitter broadcasts a signal to a specific frequency, a node publishes messages to a specific topic. And just like how a radio receiver can tune in to a specific frequency to receive the signal, a node can subscribe to a specific topic to receive messages. Multiple nodes can publish and subscribe to the same topic, just like how multiple radio transmitters can broadcast to the same frequency and multiple receivers can tune in to that frequency to receive the signal.

> Extended reading: https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html.

#### What is a service?

Surprise! Topics aren't the only way that nodes can communicate. Remember, topics operate on a _publisher-subscriber model_. However, services operate on the _request-and-response model_. The ROS 2 documentation probably puts it best.
> While topics allow nodes to subscribe to data streams and get continual updates, services only provide data when they are specifically called by a client.

<p align="center">
  <img src="https://docs.ros.org/en/humble/_images/Service-SingleServiceClient.gif" alt="ROS Service"/>
</p>

Note that there can be many clients nodes using a service, but only _one_ server node providing that service.

### ROS tools

ROS isn't just a message passing framework! It's complete with some _crazy_ useful developer tools that make debugging a ROS system easier. We'll go over some of those tools in this section.

#### RViz

RViz (short for ROS Visualization) is a 3D visualization tool that allows you to understand the _state of the robot_ in realtime. **It is not a simulator**.