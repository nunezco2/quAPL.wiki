

The following is not (yet) a thorough guide on how to develop in APL utilizing Dyalog but a guide on the things we currently know and some tips and tricks that we have learnt on the way. 

> **WARNING**
>
> At the moment the following document is mostly an internal document that help us understand some of the tools that exists in the APL environment. All of them are subject to choose and we are migrating away from a few of them. Expect things to change.

# Conceptual introduction

To properly develop code in APL we first need to understand a few concepts specific to it. 

## Project vs Package

In a lot of programming languages, the difference between a project and a package are not really important, often the words are interchangeable. In APL however, this is not the case. There is a conceptual difference between a project and a package, with different tools for each of them ([Tatin](https://tatin.dev/) and [Cider](https://github.com/aplteam/Cider)). 

The main difference between the 2, is who uses what. A user looking to just use the code will use the package 'quAPL' that they get from the Tatin package manager. A developer works with the project instead. This includes everything that the package includes with extra tests and documentation attatched to it.

# Installation of Tools
## Installation of Cider

To install Cider we first need to install Tatin. For that instructions on how to do that, please follow the [Installing Tatin](https://github.com/nunezco2/quAPL/wiki#installing-tatin) section.

Once we have Tatin loaded into our workspace we can install Cider in the same `MyUCMDs` folder with the following command:

```APL
      ]Tatin.InstallPackages [tatin]Cider [MyUCMDs]
```

> **Warning**
> You need to have the specific version 3.1 of the .NET framework installed for this work properly. Look [here](#installation-of-link) for more information.

## Installation of APLGit2

Cider requires the use of the package `APLGit2`. The installation of this is the same as the installation procedure of CIDER, simply run the following command:

```APL
      ]InstallPackages [tatin]aplgit2 [myucmds]
```

## Creation of Initialization Script

In order for Dyalog to initialize the workspace with Tatin, Cider, APLGit2 and other tools necessary for development, we need to create a script that loads those tools in the `MyUCMDs` folder. For Dyalog to run it automatically, the script should be called `setup.dyalog` and live in the `MyUCMDs` folder. The code inside the script is in the code bubble of section 5.1 in the Tatin [Installing And Updating The Tatin Client](https://tatin.dev/Assets/docs/InstallingAndUpdatingTheTatinClient.html#There-is-no-such-script-yet), simply copy the code in the script.

After installing both `Cider` and `APLGit2`, and creating the script, `MyUCMDs` folder should like this:

![image](https://github.com/nunezco2/quAPL/assets/38033108/5f031f4f-20db-4083-aa44-46f4b768512c)

With the script looking something like this (keep in mind that the code might change due to bugfixes and `Tatin` updates):
![image](https://github.com/nunezco2/quAPL/assets/38033108/2ab9d67f-3822-4828-a962-b377e68ef2bc)
 
## LINK

`LINK` is an extremely convenient tool for APL development. It has a single purpose, create a link between the Dyalog workspace and text files on disk holding the code. This means that whenever you make a change in Dyalog, `LINK` will automatically and immediately modify the corresponding file on disk and vice versa. 

Because `CIDER` will create links to the projects automatically when they are loaded in the workspace, we need to have `LINK` 

There are a few rules and limitations:
* Every “object” needs each own file in disk. If you are creating a new function in Dyalog, `LINK` will create a file for it. The only exception are namespaces, since those can by definition hold more objects inside them. Note that you cannot have a namespace inside another namespace, but you can have nested folders that work similarly inside Dyalog.
* You **NEED** to have the [3.1 version](https://dotnet.microsoft.com/en-us/download/dotnet/3.1) of the .NET framework. `LINK` will not work with any other version. 

For more information on `LINK`, please see the [official documentation](https://dyalog.github.io/link/3.0/)

# Workflow

## Working With Cider

The first step for working with a `Cider` project is to load it into our workspace. To do that we simply run the load package command, just make sure you replace the path with your path of quapl:

``` APL
    ]CIDER.OpenProject /Users/marcosf2/Documents/github/apl/quAPL -alias=quapl 
```

Note how the first time we do this, we are creating an alias for quapl. This allows us to simplify the loading of the package next time as we only need to load quapl instead of the package itself:

```APL
    ]CIDER.OpenProject [quapl]
```

When loading the project, `CIDER` will also load all the dependencies listed in the 'packages_dev/apl-dependencies.txt' file.

To edit or create new elements we simply open the editor in Dyalog like normal:

```APL 
      )ed #.quapl.measurement.measure
```

This will result in the editor being opened:

![image](https://github.com/nunezco2/quAPL/assets/38033108/7a66a2cf-b041-405a-84bd-a76de1ab114e)


## Working with Tests

### Tests Environment

To properly run tests with the `Tester2` Package we need to first create a folder called `TestCases` inside `APLSource`. These folder should contain the following 4 files:

* Initial: This file takes care of intializing anything that **every** test in the project needs to have before the test runs. For us that file looks like:

    ```APL 
        Initial
        quapl←#.quapl
    ```
* Prepare: This file is responsible for creating the Tester object, and dealing with the testing environment in general. The main difference between prepare and initial is that prepare deals with the preparation of the tester object, while initial deals with the preparation of whatever the code being tested needs. Our prepare file looks like this:

    ```APL 
        Prepare;testPath;testFilename;ask;answer;options;flag;ind
        ⍝ Creates an instance of the class `Tester2` named `T` and configures it for
        ⍝ Assumes that the project is handled by the project manager "Cider", and that there is
        ⍝ a namespace ##.CiderConfig available with the Cider config parameters.
        ⍝ As a side effect is creates a folder "TestResults" in the project's root folder if the
        ⍝ user wants to do code coverage with the `CodeCoverage` class.
        ⎕IO←1 ⋄ ⎕ML←1
        T←⎕NEW Tester2 ⎕THIS
        testPath←##.CiderConfig.HOME,'/TestResults'
    ```
* RunTests: Simple script that runs all of the tests in the `TestCases` folder. For us it looks like this:
  
  ```APL
        RunTests;htmlFilename;verbose;option
        ⍝ 1. Prepares the test framework
        ⍝ 2. Runs all test cases
        Prepare
        T.Run 0
  ```

* Cleanup: The counterpart of Initial, this script deals with the cleanup that every test will need. For us, it does not do anything but Tester2 complains when it is missing so it looks like this:

 ```APL
     {R}←Cleanup dummy

    R←0
 ```

### Writing New Tests

New tests should be located inside of the `TestCases` folder inside of APLSource. Each new test should be called following the pattern of: "Test_\<group_name>_\<number of test>". An example of this can be seen in the test cases for [Cider itself](https://github.com/aplteam/Cider/tree/main/APLSource/TestCases):

![image](https://github.com/nunezco2/quAPL/assets/38033108/5b350e0f-bc3d-4de0-87a9-1aecc332c248)

An example of a test is (Test_normalize_001)[]

All tests should start with the following code:

```APL
 R←Test_normalize_001(stopFlag batchFlag);⎕TRAP;md;ns;parms
⍝ <small description of the test>


 ⎕TRAP←(999 'C' '. ⍝ Deliberate error')(0 'N')
 R←T._Failed
```

To evaluate an expression you need to write the conditional as an argument to the `T.PassesIf` function:

```APL
R←T.PassesIf result≡correct_vector
```

The function `T.FailsIf` also exists.


The last line of the test should be an ok signal return:

```APL
R←T._OK
```

All together it looks like:

```APL
R←Test_normalize_001(stopFlag batchFlag);⎕TRAP;md;ns;parms
⍝ Tests normalization of equal vector


 ⎕TRAP←(999 'C' '. ⍝ Deliberate error')(0 'N')
 R←T._Failed

 correct_vector←(1/2*0.5)(1/2*0.5)
 result←#.quapl.mlt.normalize 1 1

 R←T.PassesIf result≡correct_vector

 R←T._OK
```

### Running Tests

After loading quapl in the workspace, we can run all of the test simply by running the command: 

```APL 
    #.quapl.TestCases.RunTests
```


# Tips & Tricks

## Cool Dyalog Settings

The following are just some settings and tricks to better use Dyalog that are not immediately apparent.

### Auto PW

Notice how when you have a long return from a statement, Dyalog starts printing in the next line even though there is extra horizontal space for it to use. To make Dyalog adapt to the horizontal space that you have, you need to have the `auto pw` in General -> Session -> Auto pw setting in general ticked.

### Faster Completion

Normally you need to wait for half a second before the autocomplete menu shows up. You can accelerate this by changing the setting in General -> Contextual help -> Autocomplete after \<insert number here> ms. We recommend 150 ms for a more comfortable experinece.

### Workspace Explorer

When working with complicated workspaces, it is very helpful to have the workspace explorer on the left. To open this go to the toolbar, View -> Show workspace Explorer.


# TODO:
- [ ] Revise that you do not need to manually install `LINK` because it is installed with `Tatin` or `Cider`.
- [ ] How you create a new `Cider` project from scratch.
- [ ] Add images showing the settings.
- [ ] Add link to the test once the PR gets approved.
