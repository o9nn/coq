# Contributing to Coq

Thank you for your interest in contributing to the Coq proof assistant!

## Getting Started

Before contributing, please familiarize yourself with the project:

1. Read the [README](README) file for an overview of the project
2. Check the [INSTALL](INSTALL) file for build instructions
3. Review the [TODO](TODO) file for ongoing tasks and improvements

## Building Coq

Coq requires:
- OCaml version 3.12.1 or later
- Camlp5 (version >= 6.02)
- GNU Make version 3.81 or later
- A C compiler

To build Coq:
```bash
./configure
make
make install  # may require superuser rights
```

For detailed installation instructions, see [INSTALL](INSTALL).

## Documentation

- Main documentation is in the `doc/` directory
- Online documentation: http://coq.inria.fr/doc
- Tutorial and FAQ: http://coq.inria.fr/getting-started

## Bug Reports

Report bugs at: http://coq.inria.fr/bugs

Please include:
- OCaml version used to compile Coq
- Coq version (`coqtop -v`)
- Configuration used
- Complete source example leading to the bug

## Questions and Discussion

Join the Coq Club mailing list for discussions about:
- Technical problems
- Questions about proof developments
- Suggestions about implementation
- Theoretical questions about typed lambda-calculi

For subscription and more info: http://coq.inria.fr/community

## License

See [LICENSE](LICENSE) for licensing information.
