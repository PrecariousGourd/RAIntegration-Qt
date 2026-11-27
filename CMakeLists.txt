cmake_minimum_required(VERSION 3.24)
project(RAIntegrationLinuxPrototype LANGUAGES C CXX)

# Experimental standalone DevKit build. This does not build the emulator DLL or
# replace the supported Visual Studio/Win32 integration.
option(RA_BUILD_QT_EDITOR "Build the experimental Qt dump-backed editor" OFF)
include(CTest)
find_package(Threads REQUIRED)

foreach(required_file IN ITEMS
    GSL/include/gsl/gsl
    rapidjson/include/rapidjson/document.h
    rcheevos/include/rc_client.h)
    if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/${required_file}")
        message(FATAL_ERROR "Missing ${required_file}. Run git submodule update --init --recursive.")
    endif()
endforeach()

# The pinned RapidJSON revision declares an assignment operator that writes to
# two const members. GCC rejects the definition even when it is never called.
# Keep the submodule pristine: copy its headers into the build tree and explicitly
# delete that unusable operator. All other dependency code remains unchanged.
set(RA_RAPIDJSON_INCLUDE_DIR "${CMAKE_CURRENT_BINARY_DIR}/generated/rapidjson/include")
file(COPY "${CMAKE_CURRENT_SOURCE_DIR}/rapidjson/include/rapidjson"
    DESTINATION "${RA_RAPIDJSON_INCLUDE_DIR}")
set(RA_RAPIDJSON_DOCUMENT "${RA_RAPIDJSON_INCLUDE_DIR}/rapidjson/document.h")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/rapidjson/include/rapidjson/document.h")
file(READ "${RA_RAPIDJSON_DOCUMENT}" RA_RAPIDJSON_DOCUMENT_CONTENT)
set(RA_RAPIDJSON_BROKEN_ASSIGNMENT
    "GenericStringRef& operator=(const GenericStringRef& rhs) { s = rhs.s; length = rhs.length; }")
set(RA_RAPIDJSON_DELETED_ASSIGNMENT
    "GenericStringRef& operator=(const GenericStringRef& rhs) = delete;")
string(FIND "${RA_RAPIDJSON_DOCUMENT_CONTENT}" "${RA_RAPIDJSON_BROKEN_ASSIGNMENT}"
    RA_RAPIDJSON_BROKEN_ASSIGNMENT_OFFSET)
string(FIND "${RA_RAPIDJSON_DOCUMENT_CONTENT}" "${RA_RAPIDJSON_DELETED_ASSIGNMENT}"
    RA_RAPIDJSON_DELETED_ASSIGNMENT_OFFSET)
if(NOT RA_RAPIDJSON_BROKEN_ASSIGNMENT_OFFSET EQUAL -1)
    string(REPLACE "${RA_RAPIDJSON_BROKEN_ASSIGNMENT}" "${RA_RAPIDJSON_DELETED_ASSIGNMENT}"
        RA_RAPIDJSON_DOCUMENT_CONTENT "${RA_RAPIDJSON_DOCUMENT_CONTENT}")
elseif(RA_RAPIDJSON_DELETED_ASSIGNMENT_OFFSET EQUAL -1)
    message(FATAL_ERROR
        "RapidJSON's GenericStringRef assignment changed. Review the Linux compatibility patch before building this dependency revision.")
endif()
file(WRITE "${RA_RAPIDJSON_DOCUMENT}" "${RA_RAPIDJSON_DOCUMENT_CONTENT}")

file(GLOB RC_API_SOURCES CONFIGURE_DEPENDS rcheevos/src/api/*.c)
file(GLOB RC_CLIENT_SOURCES CONFIGURE_DEPENDS rcheevos/src/client/*.c)
file(GLOB RC_HASH_SOURCES CONFIGURE_DEPENDS rcheevos/src/hash/*.c)
file(GLOB RC_RUNTIME_SOURCES CONFIGURE_DEPENDS rcheevos/src/runtime/*.c)
file(GLOB RC_UTIL_SOURCES CONFIGURE_DEPENDS rcheevos/src/util/*.c)
add_library(rcheevos STATIC
    ${RC_API_SOURCES} ${RC_CLIENT_SOURCES} ${RC_HASH_SOURCES}
    ${RC_RUNTIME_SOURCES} ${RC_UTIL_SOURCES})
set_target_properties(rcheevos PROPERTIES C_STANDARD 99 POSITION_INDEPENDENT_CODE ON)
target_include_directories(rcheevos PUBLIC rcheevos/include)
target_compile_definitions(rcheevos PUBLIC RC_CLIENT_SUPPORTS_HASH)
if(UNIX)
    target_link_libraries(rcheevos PUBLIC m)
endif()

# Source list matches src/devkit/RADevKit.vcxproj. Keep the Win32 presentation,
# service bootstrap, exports, and emulator DLL loader outside this target.
add_library(radevkit STATIC
    src/devkit/context/impl/ConsoleContext.cpp
    src/devkit/context/impl/DevKitContext.cpp
    src/devkit/context/impl/EmulatorMemoryContext.cpp
    src/devkit/context/impl/RcClient.cpp
    src/devkit/data/CapturedMemoryBlock.cpp
    src/devkit/data/DataModelBase.cpp
    src/devkit/data/DataModelCollection.cpp
    src/devkit/data/Memory.cpp
    src/devkit/data/ModelBase.cpp
    src/devkit/data/ModelCollectionBase.cpp
    src/devkit/data/ModelProperty.cpp
    src/devkit/data/ModelPropertyContainer.cpp
    src/devkit/data/models/AchievementModel.cpp
    src/devkit/data/models/AchievementSetModel.cpp
    src/devkit/data/models/ArrayMemoryNoteModel.cpp
    src/devkit/data/models/AssetModelBase.cpp
    src/devkit/data/models/GameAssets.cpp
    src/devkit/data/models/LeaderboardModel.cpp
    src/devkit/data/models/LocalBadgesModel.cpp
    src/devkit/data/models/MemoryNoteModel.cpp
    src/devkit/data/models/MemoryNotesModel.cpp
    src/devkit/data/models/MemoryRegionsModel.cpp
    src/devkit/data/models/PointerMemoryNoteModel.cpp
    src/devkit/data/models/RichPresenceModel.cpp
    src/devkit/data/models/StructuredMemoryNoteModel.cpp
    src/devkit/data/models/ValueMemoryNoteModel.cpp
    src/devkit/data/Requirement.cpp
    src/devkit/data/util/AchievementLogicSerializer.cpp
    src/devkit/data/util/IndirectNoteResolver.cpp
    src/devkit/data/util/TriggerValidation.cpp
    src/devkit/data/Value.cpp
    src/devkit/services/Http.cpp
    src/devkit/ui/ImageReference.cpp
    src/devkit/util/GSL.cpp
    src/devkit/util/Json.cpp
    src/devkit/util/StringBuilder.cpp
    src/devkit/util/Strings.cpp
    src/devkit/util/Tokenizer.cpp)
add_library(RAIntegration::DevKit ALIAS radevkit)
target_compile_features(radevkit PUBLIC cxx_std_17)
set_target_properties(radevkit PROPERTIES
    CXX_STANDARD 17 CXX_STANDARD_REQUIRED ON CXX_EXTENSIONS OFF POSITION_INDEPENDENT_CODE ON)
target_compile_definitions(radevkit PUBLIC RA_DEVKIT_STANDALONE=1)
target_include_directories(radevkit PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/src/devkit"
    "${CMAKE_CURRENT_SOURCE_DIR}"
    "${CMAKE_CURRENT_BINARY_DIR}/generated")
target_include_directories(radevkit SYSTEM PUBLIC GSL/include "${RA_RAPIDJSON_INCLUDE_DIR}")
target_link_libraries(radevkit PUBLIC rcheevos Threads::Threads)

file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/generated")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/generated/RA_BuildVer.h"
    "#pragma once\n#define RA_INTEGRATION_VERSION \"linux-port-prototype\"\n")

if(BUILD_TESTING)
    # Static libraries normally pull in only the objects referenced by a test.
    # Force both complete libraries into an executable to catch missing symbols
    # anywhere in the extracted DevKit and its pinned runtime dependency.
    file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/generated/devkit_link_check.cpp"
        CONTENT "int main() { return 0; }\n")
    add_executable(radevkit_link_check "${CMAKE_CURRENT_BINARY_DIR}/generated/devkit_link_check.cpp")
    target_link_libraries(radevkit_link_check PRIVATE
        "$<LINK_LIBRARY:WHOLE_ARCHIVE,radevkit,rcheevos>")
    set_property(TARGET radevkit_link_check PROPERTY LINK_LIBRARY_OVERRIDE "WHOLE_ARCHIVE,rcheevos")
    add_test(NAME radevkit.link_all COMMAND radevkit_link_check)
    add_subdirectory(tests/portable)
endif()
if(RA_BUILD_QT_EDITOR)
    add_subdirectory(tools/linux-editor)
endif()
