Welcome to the NetworkSIMS wiki!

NetworkSIMS is a java based simulator that helps to simulate the natural life events in society.You can view real time behavior of an agent(much like a SIM in SIM City) from a particular state to some other state. The agent has real time behavioral changes that happen as a result of interactions made with other agents over time. For starters, it may even help you to predict your own life depending upon your present state (though that would come with a disclaimer :P )

First things first, let's outline some constraints on what a life event is and when can it happen( you wouldn't want to be an adult when you are 2 years old, right?). So, as of current progress(10/16/2016) , we can outline the follwing life events:
(Each iteration in simulation equals 1 year)
[Image]

Now these ages are all values around when the event can happen. The actual values are governed by mathematical functions which have been well normalized. Following table summarizes these rules.
[Image]

Each agent also has parameters like skills , health ,etc. These also follow various mathematical relations.

Health:Follows parabolic relation `ax^2 + Bx`

Maximum health:

Death age(_d_):

Knowledge: Follows exponential function

`c*(1-e^(-1*(0.055)*timeFactor))`


		