# What is the NGEN project? #
This project is an amazing development effort to provide a powerful suite tools and high-level libraries to the C++ programming language.  There are three phases, and several post-projects to this entire project:

#### Phase 1: [Ngen Framework](https://github.com/zackeryfix/ngen/wiki/Ngen-Framework) ####
This consist of several decoupled libraries that offer a feature rich and complete C++ API for the rapid development of modern software applications; such as games, simulations, websites, and even complete operating systems.  These libraries are primarily focused around the current and upcoming C++ standard, but each library will have a C API that can be used as a wrapper into other languages.  

#### Phase 2: Ngen Vui ####
A visual user interface that provides a development environment for the Ngen Framework using graphical elements to generate code.  This phase is still under active design.

#### Phase 3: Ngen Kernel ####
A monolithic kernel-mode boot strap that allows for an application to run as a stand-alone operating system with nearly unlimited access to the resources on a single computer to a network of computers.  This is phase is still under active design, but the design will be finished soon and development will probably unfold parallel to Phase 2.


----
The following are several side-projects that will be developed in parallel with the phases.  They are not in any chronological order.

#### Black Knight & Theme-Engine ####
A sci-fi driven online first-person shooter game with a unique player growth system similar to ones found in modern massive multiplayer rpgs.  This game will be a testing ground for an idea that I came up with for "theme-based" map creation.  Instead of the game having a set of deterministic maps for the players to interact in, the game will have a set of themes in which the map will be generated pseudo-randomly from a seed.  The number of possible permutations is practically infinite and its possible that no player will even play the same map twice.

The seed is randomly generated before each game is played and can be seen in the game lobby, along with a randomly chosen theme.  Each game can have 2 - 12 players, and before the game (in lobby) players can opt-in to either choose a new seed or a new theme.  Players can also use their own seed to either generate a new map from a theme, or generate a map from a theme that has been previously played.

#### ####