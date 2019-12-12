# Overview
VeriATL is an Eclipse-plugin for the ATL language. It allows user to develop ATL program following deductive design-by-contract paradigm: once the users specify correctness of program via contracts, they can statically check whether the developed program meets the correctness criteria anytime during development, without running the code / preparing test cases.

# Installation
0. Download EMF (2018-09), ATL EMFTVM (4.1) and Xtend (2.20.0) as prequisites.
1. Download latest update site of VeriATL from [Github Release](https://github.com/veriatl/VeriATL/releases).
2. In Eclipse, goto Help -> Install New Software -> Add -> Archive -> Choosing the download archive -> Select VeriATL from Category -> Finish.
3. Once installed, making sure VeriATL appears in the plugin-list of Eclipse.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/install.veriatl.check.PNG"></kbd>

# Manual

This manual will walk you thorugh some of the main features of VeriATL. 

The example we used is a transformation from hierarchical state machines to flatterned ones, where compositional states are removed and transitions are re-organized.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.hsm2fsm.example.PNG"></kbd>

`[*] Complete Code for this tutorial can be found at:`

## Design Model Transformation by Contract

######  Create an ATL project

To start with, we create a container ATL project that hosts our development.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.atl.proj.create.PNG"></kbd>

`[*] If you don't see this perspective. Check Installation Section on this page`

`[*] Make sure the created project has ATL nature`

######  Create Metamodels

Model Transformation is specified over source and target metamodels. Let us create them first. 

In this example, our source metamodel is hierarchical state machine, and target model is flattened state machine.

Lets create two files `HSM.ecore` and `FSM.ecore` for source and target metamodels.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.metamodel.create.PNG"></kbd>


######  Create OCL specification.

Following design-by-contract paradigm, we first specify, using OCL expressions, about what are the behaviors our model transformation needs to have.

Lets create a file `HSM2FSMContracts.atl` to host all contracts for our model transformation.

Before fill in more contracts, we need to add some prelude at the top of `HSM2FSMContracts.atl`:

```
-- @atlcompiler emftvm
module HSM2FSMContracts;
create OUT : FSM from IN : HSM;
```

`[*] make sure -- @atlcompiler emftvm appears, otherwise VeriATL cannot detects right files to work with`

Then, we specify contracts about input/output behaviors of our model transformation.

Input behaviors, that specify what kind of input models that model transformation can be applied on, are expressed in preconditions, e.g.

```
--@pre
helper context HSM!StateMachine def: unique_hsm_sm_names(): Boolean = 
  HSM!StateMachine.allInstances()->forAll(s1,s2 | s1<>s2 implies s1.name<>s2.name);
```

Here, we specifies that all hierarchical state machines have unique names. 

`[*] Precondition need to annotated with @pre before helper classifier in contract`

Output behaviors, that specify what kind of output models that model transformation are promised to produce, are expressed in postconditions, e.g.

```
--@post
helper context FSM!StateMachine def: unique_hsm_sm_names(): Boolean = 
  HSM!StateMachine.allInstances()->forAll(s1,s2 | s1<>s2 implies s1.name<>s2.name);
```

Here, we specifies that all flattened state machines should have unique names. 

`[*] Postconditions need to annotated with @post before helper classifier in contract`

## Static Verification of Model Transformation

## Debugging Transformation


