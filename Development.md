

The following is not (yet) a thorough guide on how to develop in APL utilizing Dyalog but a guide on the things we currently know and some tips and tricks that we have learnt on the way. 

# Conceptual introduction

To properly develop code in APL we first need to understand a few concepts specific to it. 

## Project vs Package

In a lot of programming languages, the difference between a project and a package are not really important, often the words are interchangeable. In APL however, this is not the case. There is a conceptual difference between a project and a package, with different tools for each of them ([Tatin](https://tatin.dev/) and [Cider](https://github.com/aplteam/Cider)). 

The main difference between the 2, is who uses what. A user looking to just use the code will use the package 'quAPL' that they get from the Tatin package manager. A developer works with the project instead. This includes everything that the package includes with extra tests and documentation attatched to it.

# Installation of Cider

To install Cider we first need to install Tatin. For that instructions on how to do that, please follow the [Installing Tatin]([Home.md#installing-tatin](https://github.com/nunezco2/quAPL/wiki#installing-tatin)) section


# TODO list:

- [ ] Add somewhere that you need to install aplgit2 as well to have everything work fine.