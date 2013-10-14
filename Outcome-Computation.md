## Introduction

Underlying the principles of the Agora project is the idea that debates can be represented in a very simple [directed-graph structure](http://en.wikipedia.org/wiki/Directed_graph). Each argument (or node in graph nomenclature) and each attack (or directed edges) is also labelled with the number of agreement or disagreement votes that users place on them.

Using both the notion support originating from votes and the debate structure implied by the debate graph, Social Abstract Argumentation [1, 2], or SAA, is able to provide a formally justifiable outcome to a debate.


## Social Abstract Argumentation

To obtain the outcome of a debate, SAA takes computes the _social support_ of an argument or an attack based on the votes that users have placed on them. SAA then defines the outcome of a debate as a function giving each argument an "acceptability" value between 0 and 1, where 1 is completely accepted and 0 is completely refuted.

The outcome of a debate itself is a function of argument and attack social support and of the debate structure. It can be given as a solution to a system of equations, with one equation for each argument. These equations can be parametrised by using different operators. Solutions to this system of equations can also be called _fixpoints_ of the system.

It has been proven that, for well-behaved operators, there is always a solution to a debate. It has also been shown that under some further restrictions, there is at most one solution. This means that an argument in a debate can't both be accepted _and_ refuted.

The concrete semantics to be used must be deployed in a system and tested with a real userbase. It is expected that they will then undergo a period of revision and fine-tuning until they are acceptable for widespread use.


### Advantages over current systems

SAA has a few extremely important advantages over current online argumentation systems.

1. **Formally justifiable outcome**: many systems don't provide debate outcomes. SAA does so based on both voting _and_ debate structure.

2. **Granularity**: the outcome isn't about who wins or loses, but instead about which specific arguments are accepted and which are refuted.
3. **Flexible debate structure**: instead of the typical proponent/opponent two-side system, SAA allows any number of users to participate in any number of interconnected issues.
4. **Accessibility**: users decide on their level of participation. They can get more involved by proposing arguments and counter-arguments, or simply vote on arguments, thereby easily expressing their opinions.
5. **Self moderation**: instead of relying on moderators to effectively remove non-sensical or troll arguments, the community itself decides, by voting, which arguments actually have the social support to make a difference in the outcome.


### Algorithm

Work has already been done in evaluating algorithms for calculating debate outcomes [3]. The fastest performance is achieved by a relatively simple algorithm. For a single debate, it works as follows.

1. Initialise argument outcomes with their social support.
2. One argument at a time, update its outcome based on its social support and the outcomes of its attackers
3. Once all arguments have been updated, check whether there were significant updates.
  * If there weren't, then we have reached a fixpoint, and thus, a solution.
  * If there were, a fixpoint has _not_ been reached. Go back to point 2.

There might be orderings of argument updates in which the algorithm converges faster. Another question still in the open is whether parallellisation achieves faster results.


## References
[1] J. Leite and J. Martins, Social Abstract Argumentation, In T. Walsh (Ed.) Proceedings of the Twenty-Second International Joint Conference on Artificial Intelligence (IJCAI’11), AAAI Press, pages 2287-2292, 2011. [[PDF](http://centria.di.fct.unl.pt/~jleite/papers/ijcai11.pdf)]

[2] S. Egilmez, J. Martins and J. Leite, Extending Social Abstract Argumentation with votes on attacks, In E. Black, S. Modgil and N. Oren (Eds.) Procs of 2nd International Workshop on Theory and Applications of Formal Argumentation (TAFA'13), 2013. [[PDF](http://centria.di.fct.unl.pt/~jleite/papers/tafa13.pdf)]

[3] M. Aleksandrov and J. Leite, unpublished work done at [CENTRIA](http://centria.di.fct.unl.pt/)/FCT/UNL.