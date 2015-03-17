# CompleteBid

## Description

Class to hold the PAUSETA algorithm.

## Member functions
* Pauseta()
* Pauseta(ArrayList\<Bid\> myOwnPrivateBids)
* addCompleteBidToSAB(CompleteBid completeBid)
* greedyPausetaBid(Agency bidder, int stage, Requirement requirement)

## Member functions description
**Pauseta()**  
Default constructor.

**Pauseta(ArrayList\<Bid\> myOwnPrivateBids)**  
Constructor.

**addCompleteBidToSAB(CompleteBid completeBid)**  
Adds the bids of a CompleteBid to the SAB.

**greedyPausetaBid(Agency bidder, int stage, Requirement requirement)**  
The algorithm that is described in the original paper. It gets a pretty good solution to fullfil the requirements using Composite bids.
