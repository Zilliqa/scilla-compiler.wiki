## State Variable Interaction with Blockchain
This page describes the protocol, between the [Scilla Run-time Library](https://github.com/Zilliqa/scilla-backend/wiki/Scilla-Backend-Design#components-and-interaction) and the C++ Blockchain code, for fetching and updating individual state variables of a contract.

### Supported Scilla Types
The blockchain is expected to "understand" and provide direct support to access individual variables of the following types:
 - Primitive Type P: String, Int32, Int64, Int128, Uint256, Uint32, Uint64, Uint128, Uint256, ByStr and ByStrX.
 - T<sub>blob</sub> : A type which is opaque to the blockchain code and can be treated as a sequence of bytes (`std::vector<unsigned char>`).
 - Map[P<sub>1</sub>][P<sub>2</sub>][...] -> [T<sub>blob</sub>] : where all keys (indices) P<sub>i</sub> are primitive types and the value contained can be a primitive type or a T<sub>blob</sub> type.

T<sub>blob</sub> types are used by SRTL to encode Algebraic Data Types (ADTs) in Scilla. Serialization and de-serialization of T<sub>blob</sub> values are SRTL's responsibility. Note that values of T<sub>blob</sub> types can contain (one or more, wrapped) primitive typed values, but this is SRTL's responsibility and the blockchain can treat it as a single opaque value.
