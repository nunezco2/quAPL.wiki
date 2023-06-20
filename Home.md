Welcome to the quAPL wiki!

# Installation

## Installing Dyalog

Because of the heavy use of custom glyphs (the special symbols APL uses, like `⍝` or `⍨`) you need to install the Dyalog IDE to properly be able to run and use quAPL. To install Dyalog download the correct version from [here](https://www.dyalog.com/download-zone.htm?p=download). Dyalog also provides specific OS installation in [this page](https://docs.dyalog.com/18.2/setup_readme.htm)

Once Dyalog is installed you should see a window like this:
<img width="1160" alt="image" src="https://github.com/nunezco2/quAPL/assets/38033108/eb8d0015-7ed1-412d-9188-ff010e70fbf4">

## Installing Tatin

Tatin is APL's package manager. With it, we will be able to install quAPL and any other APL package that are available there. For detail instructions on how to install tatin please see their [official documentation](https://tatin.dev/Assets/docs/InstallingAndUpdatingTheTatinClient.html). If you want to get quAPL running as fast as you can, here are the steps you have to take:

* Download the latest version of Tatin client from their [release page](https://github.com/aplteam/Tatin/releases)
* Create the `MyUCMDs/` folder:
  * For Windows the location should be: `C:\Users\<username>\Documents\MyUCMs\`
  * For Linux and Mac OS the location should be: `/home/<username>/MyUCMDs/`
* Unzip Tatin client into the newly generated folder.
* From Dyalog, run: `]Tatin.Init` (you do this by typing the command in the editor and pressing enter)

## Getting quAPL Into the Workspace

Once Tatin is installed simply run:

```APL
    ]tatin.LoadPackages [tatin-test]quAPL
```

quAPL should now be usable in the current workspace.

# Getting Started

In this guide we will only go through the basics of quAPL. We highly recommend checking out a separate introduction to APL, here are a few of them:
* Mastering Dyalog APL, in particular its introduction chapter: [Mastering Dyalog APL](https://mastering.dyalog.com/Introduction.html)
* Learning APL, Goes into less detail than Mastering Dyalog APL but still very good resource: [Learning APL](https://xpqz.github.io/learnapl/intro.html)

## Basic Code Structure

quAPL is structured into separate namespaces. 
These namespaces are grouped based on what the code inisde of them is.
To access anything inside of quAPL one needs to start the call through the general workspace `##`. 
Because of this, rest of this documents we will assume that there is a reference in the current workspace to all of the namespaces in quAPL. 
To do that simply copy the following commands: 

```APL
     sng ← ##.quAPL.sng
     mlt ← ##.quAPL.mlt
     gates ← ##.quAPL.gates
     circuit ← ##.quAPL.circuit 
     show ← ##.quAPL.show
```
## Creating and Manipulating Single Qubits

We cannot achieve anything without first having qubits to play with.
To create a qubit in the ground state we call the q0 function:

```APL
      qa ← sng.q0
      qa
1
0
```

To create an excited qubit:

```APL
      qb ← sng.q1
      qb
0
1
```

We can also create a qubit in an arbitrary superposition:

```APL
    qc←sng.qx 0.2 0.8
    qc
0.9363291776
0.3511234416
```

>  **NOTE**  
>  
>  When using `qx`, you pass the probability of the qubit being in the ground step followed by the probability of the qubit in the excited state. 
>  Do not try creating a qubit with the state prefix directly since `qx` will only store the square root of the passed numbers.



Because the gates are just matrices, applying gates to qubits is as simple as perfomring a matrix multiplication operation (represeneted by `+.×` in APL)

The gates are stored in the `gates` namespace:
```APL
      gates.H
0.7071067812  0.7071067812
0.7071067812 ¯0.7071067812
```

We can apply a Hadmard gate:

```APL
      gates.H +.× qa
0.7071067812
0.7071067812
```

We can also apply an X gate and display the result in braket notation:
```APL
      gates.X +.× qa
0
1
      show.q gates.X +.× qa
|1⟩
```

## Registers

Having individual qubits can be fun, but it is rarely useful.
When working with multiple qubits we usually want to create a register.
We can create one with the function `reg` followed by the number of qubits we want to create:

```APL
      reg3←circuit.reg 3
      reg3
┌→┬─┐
↓0│1│
│ │0↓
├─┼→┤
│1│1│
│ │0↓
├─┼→┤
│2│1│
│ │0↓
└─┴→┘
```

Registers are 2d matrices, where the objects in the first column represent the index of the qubit, and the objects in the second column are column vectors representing the qubit.
To access a specific qubit, we just slice the register like any other APL array:

```APL
      reg3[1;2]
┌─┐
│1│
│0↓
└→┘
```

In the same way if we want to insert a qubit that is in a different state that is not the ground one, we simply slice the register and place the state that we want:

```APL
      reg3[1;2]←⊂ sng.q1
      reg3[2;2]←⊂ gates.H +.× sng.q0
      reg3
┌→┬────────────┐
↓0│0           │
│ │1           ↓
├─┼~──────────→┤
│1│0.7071067812│
│ │0.7071067812↓
├─┼~──────────→┤
│2│1           │
│ │0           ↓
└─┴~──────────→┘
```

>**NOTE**
>
> Note the use of the left shoe glyph, `⊂`. 
> This glyph “Encloses” the expression to its right, indicating that whatever the result of the expression it is a single object.
> This way APL knows that you are trying to insert the whole qubit vector state instead of any individual component of it.

>**WARNING**
>
> Because APL starting index is 1, when referencing qubits in APL, we need to add 1 to our index, even though in our registers the first item starts at 0.


There are two included tools that we can use to display the contents in a register.
We can show the vector state:
```APL
      show.r reg3
|0𝜑1⟩
```

Or we can show each qubit's vector state in the register:
```APL
      show.r_in reg3
┌→┬───────────────────────────────┐
↓0│|1⟩                            │
├─┼──────────────────────────────→┤
│1│0.7071067812|0⟩+0.7071067812|1⟩│
├─┼──────────────────────────────→┤
│2│|0⟩                            │
└─┴──────────────────────────────→┘
```

Having registers is nice, but when working with multiple qubits, one usually likes to work with a vector state of all the qubits directly.
To do this we can simply threading the register:

```APL
      vs← circuit.thread_reg reg3
      vs
0.7071067812
0
0
0
0.7071067812
0
0
0
```

In the same way, sometimes we have a vector state that we wish to transform into a vector state.
To do that we simply unthread the vector state:

```APL
      circuit.unthread_vs vs
┌→┬────────────┐
↓0│0.7071067812│
│ │0.7071067812↓
├─┼~──────────→┤
│1│1           │
│ │0           ↓
├─┼~──────────→┤
│2│1           │
│ │0           ↓
└─┴~──────────→┘
```

