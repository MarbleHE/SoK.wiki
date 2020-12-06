[EVA](https://github.com/microsoft/EVA/) is an FHE compiler written in C++ (it also includes a Python wrapper) developed by the Research in Software Engineering (RiSE) group and Cryptography and Privacy Research group at [Microsoft Research Redmond](https://www.microsoft.com/en-us/research/lab/microsoft-research-redmond/).

#Setup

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



Note also that *all* targets must be built for the python module installation to work (in CLion, "all targets" is not created by default but can be manually added as a configuration).
