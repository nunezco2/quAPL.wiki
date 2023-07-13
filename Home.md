Welcome to the quAPL wiki!

# Installation

## Installing Dyalog

Because of the heavy use of custom glyphs (the special symbols APL uses, like `⍝` or `⍨`) you need to install the Dyalog IDE to properly be able to run and use quAPL. To install Dyalog download the correct version from [here](https://www.dyalog.com/download-zone.htm?p=download). Dyalog also provides specific OS installation in [this page.](https://docs.dyalog.com/18.2/setup_readme.htm)

Once Dyalog is installed you should see a window like this:
<img width="1160" alt="image" src="https://github.com/nunezco2/quAPL/assets/38033108/eb8d0015-7ed1-412d-9188-ff010e70fbf4">

## Installing Tatin

Tatin is APL's package manager. With it, we will be able to install quAPL and any other APL package that are available there. For detail instructions on how to install Tatin please see their [official documentation](https://tatin.dev/Assets/docs/InstallingAndUpdatingTheTatinClient.html). If you want to get quAPL running as fast as you can, here are the steps you have to take:

* Download the latest version of Tatin client from their [release page](https://github.com/aplteam/Tatin/releases)
* Create the `MyUCMDs/` folder:
  * For Windows the location should be: `C:\Users\<username>\Documents\MyUCMs\`
  * For Linux and macOS the location should be: `/home/<username>/MyUCMDs/`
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
* Learning APL, Goes into less detail than Mastering Dyalog APL but still very good resource: [Learning APL.](https://xpqz.github.io/learnapl/intro.html)

## Basic Code Structure

quAPL is structured into separate namespaces. 
These namespaces are grouped based on what the code inside of them is.
To access anything inside quAPL one needs to start the call through the general workspace `##`. 
Because of this, rest of this document we will assume that there is a reference in the current workspace to all the namespaces in quAPL. 
To do that simply copy the following commands: 

```APL
     sng ← ##.qupal.sng
     mlt ← ##.quapl.mlt
     gates ← ##.quapl.gates
     circuit ← ##.quapl.circuit 
     show ← ##.quapl.show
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



Because the gates are just matrices, applying gates to qubits is as simple as performing a matrix multiplication operation (represented by `+.×` in APL).

The gates are stored in the `gates` namespace:
```APL
      gates.H
0.7071067812  0.7071067812
0.7071067812 ¯0.7071067812
```

We can apply a Hadamard gate:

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
To do this, we can simply thread the register:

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

## Measuring

Of course, you can have as many qubits as you want, but if you cannot measure them they are completely useless.
To measure a qubit in quAPL, you can simply use the `measure` function:

```APL
      mlt.measure sng.q0
┌→──────┬─┐
│┌→────┐│1│
│↓┌→┬─┐││0│
│││0│1│││ │
│││ │0↓││ │
││└─┴→┘││ │
│└────→┘↓ ↓
└──────→┴→┘
```

Let's unpack what measure returns. 
On the left column, `measure` will return all the measured qubits, where the left side of each item indicates the index of the measured qubit, and the right the state that was measured. 
On the left we get the resulting vector state.

This return makes more sense when measuring a qubit in a vector state containing multiple qubits.
Let's say we have a 2 qubit register, where the first qubit in a perfect superposition and the second qubit is in the ground state:
```APL
      reg2←circuit.reg 2
      reg2[1;2] ← ⊂gates.H +.× sng.q0
      reg2
┌→┬────────────┐
↓0│0.7071067812│
│ │0.7071067812↓
├─┼~──────────→┤
│1│1           │
│ │0           ↓
└─┴~──────────→┘
```

We can measure specific qubits by passing their index (starting with 0) as a left side argument.
When measuring qubit number 1, nothing changes:

```APL
      vs ← circuit.thread_reg reg2
      vs
0.7071067812
0
0.7071067812
0
      1 mlt.measure vs
┌→──────┬────────────┐
│┌→────┐│0.7071067812│
│↓┌→┬─┐││0           │
│││1│1│││0.7071067812│
│││ │0↓││0           │
││└─┴→┘││            │
│└────→┘↓            ↓
└──────→┴~──────────→┘
```

We can see that we measure that qubit number 1 is in the ground state and our vector state remains the same. 
However, when measure qubit number 0:

```APL
      0 mlt.measure vs
┌→──────┬─┐
│┌→────┐│0│
│↓┌→┬─┐││0│
│││0│0│││1│
│││ │1↓││0│
││└─┴→┘││ │
│└────→┘↓ ↓
└──────→┴→┘
```

We see that the vector state now collapsed to a specific state.
Measuring rolls the dice for you, and chooses a specific state based on the probabilities of that state. 
If we measure qubit 0 in the same vector state again there is a %50 chance of getting that qubit in the ground state instead:

```APL
      0 mlt.measure vs
┌→──────┬─┐
│┌→────┐│1│
│↓┌→┬─┐││0│
│││0│1│││0│
│││ │0↓││0│
││└─┴→┘││ │
│└────→┘↓ ↓
└──────→┴→┘
```

For another example of how measure works, let's say I have a register with 3 qubits, all of them in a perfect superposition:

```APL
      reg3
┌→┬────────────┐
↓0│0.7071067812│
│ │0.7071067812↓
├─┼~──────────→┤
│1│0.7071067812│
│ │0.7071067812↓
├─┼~──────────→┤
│2│0.7071067812│
│ │0.7071067812↓
└─┴~──────────→┘
```

We can measure qubit 1:

```APL
      1 mlt.measure circuit.thread_reg reg3
┌→──────┬───┐
│┌→────┐│0.5│
│↓┌→┬─┐││0.5│
│││1│1│││0  │
│││ │0↓││0  │
││└─┴→┘││0.5│
│└────→┘│0.5│
│       │0  │
│       ↓0  ↓
└──────→┴~─→┘
```

As we can see only qubit 1 has collapsed the other 2 remain in the superposition.
We can also measure only qubits 0 and 2:

```APL
      0 2 mlt.measure circuit.thread_reg reg3
┌→──────┬────────────┐
│┌→────┐│0.7071067812│
│↓┌→┬─┐││0           │
│││0│1│││0.7071067812│
│││ │0↓││0           │
││└─┴→┘││0           │
│├────→┤│0           │
││┌→┬─┐││0           │
│││2│1│││0           │
│││ │0↓││            │
││└─┴→┘││            │
│└────→┘↓            ↓
└──────→┴~──────────→┘
```

And finally, passing no left side argument will measure all the qubits in the vector state:

```APL
      mlt.measure circuit.thread_reg reg3
┌→──────┬─┐
│┌→────┐│0│
│↓┌→┬─┐││1│
│││0│1│││0│
│││ │0↓││0│
││└─┴→┘││0│
│├────→┤│0│
││┌→┬─┐││0│
│││1│1│││0│
│││ │0↓││ │
││└─┴→┘││ │
│├────→┤│ │
││┌→┬─┐││ │
│││2│0│││ │
│││ │1↓││ │
││└─┴→┘││ │
│└────→┘↓ ↓
└──────→┴→┘
```

## Circuit Stages

Applying individual gates to individual qubits manually with quAPL might be simple but applying specific gates to a whole register or vector state, not so much.
With the `stage` function we can apply any gate (including 2 qubit gates) to any specific qubit in a vector state.
Let's go back to the mixed 3 qubit register: 

```APL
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

If I wanted to apply a Hadamard gate to qubit 2, with the `stage` function that is very simple.

First we convert the register to a vector state:

```APL
      vs ← circuit.thread_reg reg3
      vs
0
0
0
0
0.7071067812
0
0.7071067812
0
```

And we simply apply the circuit stage that we want:

```APL
      ((2) (⊂gates.H)) circuit.stage vs
0
0
0
0
0.5
0.5
0.5
0.5
```

As we can see a Hadamard gate has effectively been applied to qubit 2.

> **NOTE**
>
> It is important to pass the left side argument of stage correctly. 
> The left side argument is composed of 2 elements, first are the index of the qubits you are applying the gates and the second what gates are being applied to the same ordered qubits.
> Note that both the indices and gates are in their own parenthesis and also note that when a single gate is being applied, this needs to be enclosed with the glyph `⊂`.

Let's do an example with a 2 qubit gate and single qubit gate at the same time.

If we take the original vector state and apply a CNOT gate to qubits 0 and 2 and another Hadamard gate to qubit 1, the code looks like:

```APL
      res ← ((0 2 1) (gates.CNOT gates.H)) circuit.stage vs
      res
0
0
0
0
0
1
0
0
      circuit.unthread_vs res
┌→┬─┐
↓0│0│
│ │1↓
├─┼→┤
│1│1│
│ │0↓
├─┼→┤
│2│0│
│ │1↓
└─┴→┘
```

As we can see, both gates have been applied to the correct gates at the same time.