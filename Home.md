Welcome to the NetworkSIMS wiki!

NetworkSIMS is a java based simulator that helps to simulate the natural life events in society.You can view real time behavior of an agent(much like a SIM in SIM City) from a particular state to some other state. The agent has real time behavioral changes that happen as a result of interactions made with other agents over time. For starters, it may even help you to predict your own life depending upon your present state (though that would come with a disclaimer.)

First things first, let's outline some constraints on what a life event is and when can it happen( you wouldn't want to be an adult when you are 2 years old, right?). So, as of current progress(10/16/2016) , we can outline the follwing life events:
(Each iteration in simulation equals 1 year)

![life events](http://i.imgur.com/bVx7ybD.jpg)

Now these ages are all values around when the event can happen. The actual values are governed by mathematical functions which have been well normalized. Following table summarizes these rules.
![rules](http://i.imgur.com/dANqKq0.jpg)

Each agent also has parameters like skills , health ,etc. These also follow various mathematical relations.Each agent has a mentor associated with itself. This mentor sets the bar for the amount of knowledge it can attain. The number of mentees associated with a mentor also follows _normal distribution_ with a mean of _3_ and standard deviation of _1_. The once a mentee reaches the level of its mentor, the link between them is detached signifying the real life behavior of graduation from school or college.Each agent chooses a profession. The age at which profession is chosen also follows _normal distribution_ with a mean of _16_ and standard deviation of _1_. 


Health:Follows parabolic relation `ax^2 + Bx`

Maximum health(_k_): Follows random normal distribution with mean 180 and standard deviation of 20.

`a` and `b` can be calculated using calculus for a given maximum health and for a given maximum age(_d_). For a given parabola it is:

` a = k / (t * t - d * t)`

` b = -k * d / (t * t - d * t)`

_t_ is the age at which maximum health is achieved and follows a normal distribution with mean of 27 and standard deviation of 7.


Knowledge: Follows exponential function and is calculated as:

`c*(1-e^(-1*(0.055)*timeFactor))`


		