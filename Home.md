Welcome to the quAPL wiki!

# Installation

## Installing Dyalog

Because of the heavy use of custom glyphs (the special symbols APL uses, like `⍝` or `⍨`) you need to install the Dyalog IDE to properly be able to run and use quAPL. To install Dyalog download the correct version from [here](https://www.dyalog.com/download-zone.htm?p=download). Dyalog also provides specific OS installation in [this page](https://docs.dyalog.com/18.2/setup_readme.htm)

Once Dyalog is installed you should see a window like this:
<img width="1160" alt="image" src="https://github.com/nunezco2/quAPL/assets/38033108/eb8d0015-7ed1-412d-9188-ff010e70fbf4">

Before following with the installation process, we recommend ready the getting started section ADD A LINK TO THE GETTING STARTED PAGE

## Installing Tatin

Tatin is APL's package manager. With it, we will be able to install quAPL and any other APL package that are available there. For detail instructions on how to install tatin please see their [official documentation](https://tatin.dev/Assets/docs/InstallingAndUpdatingTheTatinClient.html). If you want to get quAPL running as fast as you can, here are the steps you have to take:

* Download the latest version of Tatin client from their [release page](https://github.com/aplteam/Tatin/releases)
* Create the `MyUCMDs/` folder:
  * For Windows the location should be: `C:\Users\<username>\Documents\MyUCMs\`
  * For Linux and Mac OS the location should be: `/home/<username>/MyUCMDs/`
* Unzip Tatin client into the newly generated folder.
* From Dyalog, run: `]Tatin.Init` (you do this by typing the command in the editor and pressing enter)

## Getting quAPL into the workspace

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
Because of this and through the rest of this documents we will assume that there is a reference in the current workspace to all of the namepsaces in quAPL. 
To do that simply copy the following commands: 

```APL
     sng ← ##.quAPL.sng
     mlt ← ##.quAPL.mlt
     gates ← ##.quAPL.gates
     circuit ← ##.quAPL.circuit 
     show ← ##.quAPL.show
```
## Creating and Manipulating qubits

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
>  When using qx, you pass the probability of the qubit being in the ground step followed by the probability of the qubit in the excited state. 
>  Do not try creating a qubit with the state prefix directly since qx will only store the square root of the passed numbers.

