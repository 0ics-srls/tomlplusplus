# SCIP indexing for header-only github.com-marzer-tomlplusplus

This branch ships a synthetic translation unit (`_scip/stub.cpp`) plus a
matching `compile_commands.json` so the standard `scip-indexer-cpp`
container can index this header-only library.

When the dashboard clones this branch, the indexer detects
`compile_commands.json` at the root, skips cmake, and runs scip-clang
directly on the stub — which transitively pulls in every header reachable
from `toml.hpp`.
