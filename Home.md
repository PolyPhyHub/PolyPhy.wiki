## This is the documentation of polyphy🧬 <br>
PolyPhy is an interactive visualization and model-fitting tool that provides a novel approach to investigating cosmological datasets. Through a fast computational simulation method inspired by the behavior of Physarum polycephalum, a unicellular slime mold organism that efficiently forages for nutrients, astrophysicists can extrapolate from sparse datasets, such as galaxy maps archived in the Sloan Digital Sky Survey, and then use these extrapolations to inform analyses of a wide range of other data, such as spectroscopic observations captured by the Hubble Space Telescope. Researchers can interactively update the simulation by adjusting model parameters, and then investigate the resulting visual output to form hypotheses about the data. We describe details of PolyPhy's simulation model and its interaction and visualization modalities, and we evaluate PolyPhy through three scientific use cases that demonstrate the effectiveness of our approach.

PolyPhy has two tightly coupled main components: simulation and visualization.

The simulation component implements the MCPM algorithm to reconstruct an optimal transport network given a set of point data in 3D space. Such data can represent the distribution of galaxies or dark matter halos, typically on the scales of 100s of megaparsecs. MCPM uses a swarm of millions of particle-like agents to explore the simulation domain.

The visualization component facilitates analysis tasks of the estimated network. Thanks to the interactive nature of PolyPhy, we can observe changes in the estimate in response to changing MCPM parameters. The main concern is whether the reconstruction fits the input data (i.e. all the input points are contained in it) as well as the plausibility of the obtained filamentary structures.
### Contents
- [Overview](https://github.com/PolyPhyHub/PolyPhy/wiki/Overview)
  - [How to use polphy](https://github.com/PolyPhyHub/PolyPhy/wiki/Overview#how-to-use-polyphy)
  - [Tox](https://github.com/PolyPhyHub/PolyPhy/wiki/Overview#tox)
  - [Services](https://github.com/PolyPhyHub/PolyPhy/wiki/Overview#services)
- [Contributing](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing)
- [Issue Report](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#issue-reports)
- [Documentation Improvements](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#documentation-improvements)
- [Code Contributions](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#code-contributions)  
  - [Submit an issue](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#submit-an-issue)
  - [Create an environment](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#create-an-environment)
  - [Clone the repository](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#clone-the-repository)
  - [Implement your changes](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#implement-your-changes)
  - [Submit your contribution](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#submit-your-contribution)
  - [Troubleshooting](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#troubleshooting)
- [Maintainer](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#maintainer-tasks)
  - [Release](https://github.com/PolyPhyHub/PolyPhy/wiki/Contributing#releases)
- [License](https://github.com/PolyPhyHub/PolyPhy/wiki/License)
- [Author](https://github.com/PolyPhyHub/PolyPhy/wiki/Authors)
- [Developer's guide](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide)
  - [Required Modules](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide#required-modules)
  - [Installation](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide#installation)
  - [Create Release](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide#create-release)
  - [Documentation](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide#documentation)
  - [Collaborative Workflows with GitHub](https://github.com/PolyPhyHub/PolyPhy/wiki/Developer's-guide#collaborative-workflows-with-github)
- [Changelog](https://github.com/PolyPhyHub/PolyPhy/wiki/Changelog)
  - [Version 0.0.1-dev](https://github.com/PolyPhyHub/PolyPhy/wiki/Changelog#version-001-dev)
- [Code of Conduct](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct)
  - [Our Pledge](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#our-pledge)
  - [Our Standards](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#our-standards)
  - [Our Responsibilities](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#our-responsibilities)
  - [Scope](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#scope)
  - [Enforcement](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#enforcement)
  - [Attribution](https://github.com/PolyPhyHub/PolyPhy/wiki/Code-of-Conduct#attribution)
































