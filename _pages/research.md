---
layout: archive
title: "Research agenda"
permalink: /research/
author_profile: true
---

<div class="research-agenda" markdown="1">

I work at the intersection of algebraic geometry and quantum many-body physics. I study how the geometry of tensor networks determines which quantum states they can represent and how efficiently we can compute ground states and excitations.

## Algebraic geometry of tensor networks

*What can the graph of a tensor network tell us about the equations and degree of its variety?*

Andrea Rosana and I used integral geometry to derive a combinatorial formula for the degree of tensor train varieties and implemented it in Julia. In joint work with Serkan Hoşten, Niharika Chakrabarty Paul and Dmitry Skurt, I proved that minors of matrix flattenings generate the prime ideals of tree tensor network varieties. I am interested in how far these results extend to networks with cycles.

[Degree of tensor train varieties](https://arxiv.org/abs/2606.11847) · [Equations of tree tensor network varieties](https://arxiv.org/abs/2608.19071) · [TTVarietyDegree.jl](https://github.com/OTPS3141/TTVarietyDegree.jl)
{: .research-links}

## Geometry of quantum excitations

*Which excitations can we capture by varying a matrix product state (MPS) infinitesimally?*

Iacopo Carusotto and I developed a tangent-space method for computing excitation spectra in finite, non-uniform quantum chains. We tested it on the Bose–Hubbard model. Using a technique we call *rank tomography*, we can read off the dimension of each particle-number sector of the tangent space from the Schmidt ranks of the reference state. I want to understand which low-energy excitations we miss when those dimensions are too small.

[Excitation spectra and rank tomography of finite MPS tangent spaces](https://arxiv.org/abs/2607.05269)
{: .research-links}

## Numerical algebraic geometry for quantum many-body systems

*When can we follow a variational ground state as the Hamiltonian changes?*

With Oskar Henriksson, I use homotopy continuation to track a known ground state from one Hamiltonian to another. To identify where this procedure can fail, we study two discriminants of the variational energy landscape. We compute them symbolically or use pseudo-witness sets to study them numerically.

From March to June 2027, I will be a Visiting Graduate Fellow at UCLA’s Institute for Pure and Applied Mathematics (IPAM) for the programme [Numerical Algebraic Geometry and Correlated Electrons](https://www.ipam.ucla.edu/programs/long-programs/numerical-algebraic-geometry-and-correlated-electrons-generalized-grassmannians-response-functions-and-excited-states/).

</div>
