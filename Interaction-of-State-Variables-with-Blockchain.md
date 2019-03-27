This page describes the protocol, between the [Scilla Run-time Library](https://github.com/Zilliqa/scilla-backend/wiki/Scilla-Backend-Design#components-and-interaction) and the C++ Blockchain code (BC), for fetching and updating individual state variables of a contract.

SRTL, and all of the [Scilla Virtual Machine (SVM)](https://github.com/Zilliqa/scilla-backend/wiki/Scilla-Backend-Design#components-and-interaction) is designed to be independent of BC, and hence can be built as a shared library whose functions can be called from BC. To facilitate queries in the other direction, i.e., from SRTL to BC, we adopt the convention that BC registers certain mandatory functions with SRTL so that SRTL can callback through them. More on this later.

### State variable types

 - `BVec`. The fundamental type representing a sequence of bytes.
 - Map[k<sub>1</sub>][k<sub>2</sub>][...] -> `BVec`. A possibly nested map, each of whose keys k<sub>i</sub> is a `BVec` value and the final value is also `BVec`.

### Encoding of variables

`BVec` values are encoded as `std::vector<unsigned char>`. It is the responsibility of SRTL to serialize values of Scilla's primitive types and ADTs into `BVec` values.

Map typed values require extra discussion because of the requirement of serializing whole Maps. This requirement arises when the Scilla program accesses a map variable with lesser indices (including 0) than the maximum. In other words, Scilla programs can operate on entire Maps, treating them as immutable values, and we need a way to encode them. Map values are encoded using [RLP](https://github.com/ethereum/wiki/wiki/RLP). While exchange of Map values b/w SRTL and BC is in RLP, BC is free to store Maps using [Patricia Trees](https://github.com/ethereum/wiki/wiki/Patricia-Tree) for efficient access. When all indices are provided, it is assumed that each access has a cost that is constant factor of the number of indices, summed up with the size of the fetched value itself (and gas charged accordingly). When Map values are communicated as a whole, the gas charged will be linear in the cost of the size of the Map value (which will be the sum of sizes of keys and values).

### Setting up variable storage

For each state variable, to enable BC to make optimal decisions on the storage format (for example, using Patricia Trees for nested Maps), SRTL provides type information with the following API.

```cpp
struct SRTL_TypeInfo {
  std::string vname; // variable name
  enum type {
    BVEC, MAP
  } t;
  unsigned numIndices; // valid only when t == MAP
};

void getStateVariableTypes(std::vector<SRTL_TypeInfo> &tInfo);

```

### APIs for state variable fetch and update

BC will provide the following APIs for fetching and updating state variables that can be called during contract execution. As mentioned earlier, these APIs will be registered in SRTL, by BC, as callbacks, enabling SRTL to call them.

```cpp
typedef std::vector<unsigned char> BVec;
bool getValue(std::string name, BVec &value);
bool setValue(std::string name, const BVec &value);
bool getMapValue(std::string name, const std::vector<BVec> &indices, BVec &value);
bool setMapValue(std::string name, const std::vector<BVec> &indices, const BVec &value);
```

While the basic operations of these functions are straight-forward, it is to be noted that the value being passed (in either direction) can be a Map (in RLP encoding) when
 - get/setValue on a Map variable
 - get/setMapValue on a Map variable with number of indices specified strictly lesser than the maximum.

### Registration of callbacks
To enable SRTL to call functions in BC without having build dependence on BC code, it is required that BC register with the following mandatory callback registration APIs. These callback registrations must be done prior to deploying or execution a contract using SVM.

```cpp
typedef std::function<bool(std::string name, BVec &value)>
        GetValueType;
typedef std::function<bool(std::string name, const BVec &value)>
        SetValueType;
typedef std::function<bool(std::string name, const std::vector<BVec> &indices, BVec &value)> 
        GetMapValueType;
typedef std::function<bool(std::string name, const std::vector<BVec> &indices, const BVec &value)> 
        SetMapValueType;

void registerGetValue(GetValueType f);
void registerSetValue(SetValueType f);
void registerGetMapValue(GetMapValueType f);
void registerSetMapValue(SetMapValueType f);

```