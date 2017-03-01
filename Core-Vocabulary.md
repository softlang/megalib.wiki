# Core Vocabulary
This page introduces the core subtypes of entities and their classifying and other relationships.

## Language
_Languages_ are sets of digital entities that are defined by their concrete syntax, abstract syntax, well-formedness constraints and their semantics. For their detailled classification, refer to the article on Language Classification.

## Artifact
An _Artifact_ is a digital entity classified by the following main properties. An _Artifact_ can have a certain _role_ in a setting. For example, when using ANTLR you use a _Grammar_ written in ANTLR's .g4 format. 

      hasRole < Artifact # Role.
      elementOf < Artifact # Language
      manifestsAs < Artifact # Manifestation

### partOf

### manifestsAs

### hasRole

### conformsTo

### correspondsTo

### represents

## Function

### Function Application

## Technology

### implements

### uses

### reuses

### facilitates

### supports

### belongsTo

### bridgesTo

### managedBy

### deployedAs

### partOf

## System

### uses

### reuses

### partOf