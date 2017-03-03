This page introduces the core types and relations. Every thing that we want to talk about is a conceptual instance of the type _Entity_. 

## Language
_Languages_ are sets composed of digital entities. The sets are defined by their concrete syntax, abstract syntax, well-formedness constraints and their semantics. For their detailled classification, refer to the page on 'Language Classification'.

## Artifact
An _Artifact_ is a digital entity classified by the following main properties. Every artifact is an element of exactly one language. An _Artifact_ can have a certain _role_ in a setting. For example, when using ANTLR you use a _Grammar_ written in ANTLR's .g4 format. 

      hasRole < Artifact # Role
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