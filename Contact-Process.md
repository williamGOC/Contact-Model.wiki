# Physical Introduction
The contact process is defined as a stochastic model with an absorbing state and time
evolution governed by a master equation. It is possibly the simplest model exhibiting
a phase transition in one dimension. The model was introduced by Harris (1974)
who showed that, in the thermodynamic limit, the model presents an active state
in addition to the absorbing state. This is a relevant result if we bear in mind that
for finite systems, studied in numerical simulations, the absorbing state is always
reached if we wait enough time. This time is smaller the closest the system is to the
point that determines the transition from the active to the absorbing state.

The contact process can also be viewed as a model for an epidemic spreading.
The process is defined on a lattice where at each site resides an individual that
might be susceptible (empty site) or infected (occupied site). The susceptible
individuals become infected if at least one individual in the neighborhood is
infected. The rate of infection is proportional to the number of infected individuals
in the neighborhood. In addition to the process of infection, there is a process related
to the recovery of the infected. They cease to be infected spontaneously and become
susceptible, that is, the recovery does not provide immunity to the individuals. As
we see, it is a dynamic process in which the individuals are infected and recover continuously. However, in the time evolution the system may reach a state in which
there is no infected individual anymore, all individuals had become susceptible.
In this case, the epidemic does not have any means to spread and this state is a
stationary absorbing state. The system may also evolve to a stationary state in which
the epidemic never ceases completely but also does not contaminate the totality of
the individuals because they always can recover spontaneously. Next, we formally
present the model.