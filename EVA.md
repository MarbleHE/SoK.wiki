[EVA](https://github.com/microsoft/EVA/) is an FHE compiler written in C++ (it also includes a Python wrapper) developed by the Research in Software Engineering (RiSE) group and Cryptography and Privacy Research group at [Microsoft Research Redmond](https://www.microsoft.com/en-us/research/lab/microsoft-research-redmond/).

# Setup

## Windows
When using WSL on Windows, note that there is an [issue](https://askubuntu.com/questions/1129782/running-python3-setup-py-bdist-wheel-on-a-mnt-c-path-results-in-a-errno) with python's `bdist_*` commands failing on mounted drives (e.g. `/mnt/c/` in WSL) that can be fixed by granting "Full control" to "Authenticated Users" in the Windows File settings for the EVA source code folder.

## Out-of-source build
By default, EVA (at least in its initial version which we evaluated for this SoK) does not copy the `/tests` folder to the CMake binary directory.
By adding a `CMakeList.txt` file to the folder with the content below and an `add_subdirectory(tests)` to the top-level `CMakeLists.txt`, this can be resolved.
```
add_custom_target(tests ALL DEPENDS python)
add_custom_command(TARGET tests
    POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
)
```

## CLion
* Note that *all* targets must be built for the python module installation to work (in CLion, "all targets" is not created by default but can be manually added as a configuration).
* If compiling using WSL, CLion will call cmake via its absolute path, not from a shell in the code directory, and won't have venv0s sourced. Therefore, results will differ between CLion's cmake and executing cmake in the same folder in bash. 
One can specify the target python environment for find_package(Python) by setting `-DPython_ROOT_DIR="/home/alexander/.pyenv/versions/3.7.2/"` in CLion's cmake options

# Protocol Buffer IR
EVA uses the following language to represent programs:
`eva.proto`
```
// Copyright (c) Microsoft Corporation. All rights reserved.
// Licensed under the MIT license.

syntax = "proto3";

package eva.msg;

message Term {
    uint32 op = 1;
    // Absolute indices to list of terms
    repeated uint64 operands = 2;
    repeated Attribute attributes = 3;
}

message ConstantValue {
    uint32 size = 1;
    // If sparse_indices is set then values are interpreted as a sparse set of values
    // Otherwise values is interpreted as dense with broadcasting semantics and size must divide vec_size
    // If values is empty then the whole constant is zero
    repeated double values = 2;
    repeated uint32 sparse_indices = 3;
}

message Attribute {
    uint32 key = 1;
    oneof value {
        uint32 uint32 = 2;
        sint32 int32 = 3;
        uint32 type = 4;
        ConstantValue constant_value = 5;
    }
}

message TermName {
    uint64 term = 1;
    string name = 2;
}

message Program {
    uint32 ir_version = 1;
    string name = 2;
    uint32 vec_size = 3;
    repeated Term terms = 4;
    repeated TermName inputs = 5;
    repeated TermName outputs = 6;
}
```

However, when saving a program using the Python interface `save(EvaProgram, string)`, the saved protobuf is actually of type `known_type.proto`:
```
// Copyright (c) Microsoft Corporation. All rights reserved.
// Licensed under the MIT license.

syntax = "proto3";

package eva.msg;

import "google/protobuf/any.proto";

message KnownType {
    google.protobuf.Any contents = 1;
    string creator = 2;
}
```

So, to access the actual program saved using `save(poly, 'poly.eva')` in this snippet
```
poly = EvaProgram('Polynomial', vec_size=8)
with poly:
    x = Input('x')
    Output('y', 3 * x ** 2 + 5 * x - 2)

poly.set_output_ranges(20)
poly.set_input_scales(20)

compiler = CKKSCompiler()
poly, params, signature = compiler.compile(poly)

save(poly, 'poly.eva')
save(params, 'poly.evaparams')
save(signature, 'poly.evasignature')
```

we have to do the following:
```
import known_type_pb2
import eva_pb2

with open('poly.eva', 'rb') as f:
    read_kt = known_type_pb2.KnownType()
    read_kt.ParseFromString(f.read())
    read_eva = eva_pb2.Program()
    print(read_eva.ParseFromString(read_kt.contents.value))
   
```

where the two imported modules are crated via `protoc --python_out=. known_type.proto` and `protoc --python_out=. eva.proto` (on the shell).


