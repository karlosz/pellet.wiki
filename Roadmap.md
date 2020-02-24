We want to efficiently break down the work for an initial implementation. My idea of a roadmap, where priorities are ranked by P1...Pn...

- Define front-end -- for a programming language with syntax this means:
  + Convert textual representation to an objectified in memory representation (P1).
    - Make sure we keep track (or allow implementing in the future) source locations. (P4)
  + Create an AST in that representation (P1).
- Design middle end IR/IRs:
  + Define an initial IR (P1)
  + Convert AST to this initial IR (P1)
    - Should be straightforward. Use a CPS-like algorithm if we are translating to a flowgraph
  + Put more thought into the IR (P2)
- Define backend IR (P1):
  + Find out if feasible to just target CPython bytecodes.
  + If not, either:
    - Define an IR akin to CMUCL-Python's VMR and write an interpreter for this IR.
      - Would be easy to produce machine code from this.
    - Simply write an IR interpreter. 
- Figure out how to bootstrap nicely (P4)
- Write runtime system
  - Define memory layout of objects (P2)
  - Write GC (P2)
  + Can avoid this stuff if we target CPython bytecode VM initially.