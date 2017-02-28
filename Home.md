Style guidelines:
- Cached variables must start with `CXXBASICS_` prefix
- CMake messages must start with `[cxxbasics]`
- Modules that define functions must start with `Fn`, ex: `FnMktemp.cmake`
- Modules that define macros must start with `Macro`, ex: `MacroMktemp.cmake`
- Modules that help finding something in the system(ex: a binary), must start with `Search`, ex: `SearchClangTidy.cmake` - currently, `Find` prefix is intentionally not used because the user might get confused and naming conflicts might appear.
- Modules that activate a feature must start with `Use`, ex: `UseClangTidy.cmake`
- 2 spaces indentation
- CMake messages with good results will have the prefix `[cxxbasics][✓]`(U+2713) and bad results with `[cxxbasics][✗]`(U+2717)