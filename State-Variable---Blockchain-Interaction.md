This page describes the protocol, between the [Scilla Run-time Library](https://github.com/Zilliqa/scilla-backend/wiki/Scilla-Backend-Design#components-and-interaction) and the C++ Blockchain code, for fetching and updating individual state variables of a contract.

### State Variable Types
 - `typedef std::vector<unsigned char> bvec`. The fundamental type representing a sequence of even numbered bytes.
 - Map[k<sub>1</sub>][k<sub>2</sub>][...] -> bvec. A possibly nested map, each of whose keys is a `bvec` and the final value is a `bvec`.

### Encoding Maps
It is the responsibility of SRTL to encode Scilla's primitive types and ADTs into `bvec`. Map types require extra discussion because of the requirement of serializing whole Maps. This requirement arises when the Scilla program accesses a map variable with lesser indices (including 0) than the maximum. In other words, Scilla programs can operate on entire Maps, treating them as immutable values, and we need a way to encode them.
