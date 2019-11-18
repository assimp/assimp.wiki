# CMake options for Assimp
## Tests
To disable tests:
`SET (ASSIMP_BUILD_TESTS CACHE BOOL OFF)`

## Supported Importer Selection
By default Assimp will only include all released importers.

To disable a single Importer: `SET (ASSIMP_BUILD_XXX_IMPORTER CACHE BOOL OFF)`

Where XXX is the ALL_CAPS name of the Importer. For example:

`SET (ASSIMP_BUILD_3DS_IMPORTER CACHE BOOL OFF)`

## Supported Exporter Selection
By default Assimp will include all released exporters.

To disable a single Exporter: `SET (ASSIMP_BUILD_XXX_EXPORTER CACHE BOOL OFF)`

Where XXX is the ALL_CAPS name of the Exporter. For example:

`SET (ASSIMP_BUILD_ASSBIN_EXPORTER CACHE BOOL OFF)`