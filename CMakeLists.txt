################################################################################
# Copyright (C) 2014-2025 GSI Helmholtzzentrum fuer Schwerionenforschung GmbH  #
#                                                                              #
#              This software is distributed under the terms of the             #
#              GNU Lesser General Public Licence (LGPL) version 3,             #
#                  copied verbatim in the file "LICENSE"                       #
################################################################################
#
# FairExamples is a standalone project that builds the FairRoot examples,
# tutorials and template projects against an already installed FairRoot.
#
# It is meant to be configured and built out-of-the-tree. Point the standard
# FairRoot / fairsoft environment variables at your installations first:
#
#   export SIMPATH=/path/to/fairsoft/installation
#   export FAIRROOTPATH=/path/to/fairroot/installation
#
#   cmake -S . -B build
#   cmake --build build
#
# SIMPATH is used to locate the fairsoft dependencies (ROOT, Boost, FairMQ,
# fmt, ...), while FAIRROOTPATH locates the installed FairRoot, which provides
# the `FairRoot::*` imported targets as well as the build helper CMake modules
# (FairMacros, ROOTMacros, ...) under `<FAIRROOTPATH>/share/fairbase/cmake/modules`.
# Both can alternatively be passed as CMake variables (-DSIMPATH=... -DFAIRROOTPATH=...).
#
cmake_minimum_required(VERSION 3.18...3.31 FATAL_ERROR)

set(PROJECT_MIN_CXX_STANDARD 17)

project(FairExamples VERSION 1.0.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CTest)

# Local CMake helpers (test macros) that are not shipped with FairRoot
list(PREPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# Generate compile_commands.json file (https://clang.llvm.org/docs/JSONCompilationDatabase.html)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Honour the SIMPATH convention used across FairRoot / fairsoft
if(DEFINED ENV{SIMPATH})
  set(SIMPATH $ENV{SIMPATH})
  list(PREPEND CMAKE_PREFIX_PATH ${SIMPATH})
else()
  set(SIMPATH "")
endif()

# If FAIRROOTPATH is provided (cache or environment), seed the search paths so
# that FairRoot's own FindFairRoot.cmake is found first.
if(NOT DEFINED FAIRROOTPATH AND DEFINED ENV{FAIRROOTPATH})
  set(FAIRROOTPATH $ENV{FAIRROOTPATH})
endif()
if(FAIRROOTPATH)
  list(PREPEND CMAKE_PREFIX_PATH "${FAIRROOTPATH}")
  list(PREPEND CMAKE_MODULE_PATH "${FAIRROOTPATH}/share/fairbase/cmake/modules")
endif()

# Load the basic FairCMakeModules helpers (find_package2, FairSummary, ...)
find_package(FairCMakeModules 0.2 QUIET REQUIRED)
include(FairFindPackage2)
include(FairSummary)

# The installed FairRoot is the single source of the imported `FairRoot::*`
# targets. This defines `FairRoot_PREFIX` (and, via FindFairRoot.cmake,
# `FAIRROOTPATH`, `FAIRROOT_INCLUDE_DIR`, `FAIRROOT_LIBRARY_DIR`).
find_package2(PUBLIC FairRoot VERSION 19.0 REQUIRED)

# Normalise the FairRoot location / helper directories. Works for both module
# and config mode discovery.
if(NOT FAIRROOTPATH)
  set(FAIRROOTPATH ${FairRoot_PREFIX})
endif()
if(DEFINED FairRoot_CMAKE_MODULES_DIR)
  set(FAIRROOT_CMAKE_MODULES_DIR ${FairRoot_CMAKE_MODULES_DIR})
else()
  set(FAIRROOT_CMAKE_MODULES_DIR ${FAIRROOTPATH}/share/fairbase/cmake/modules)
endif()
if(NOT FAIRROOT_INCLUDE_DIR)
  set(FAIRROOT_INCLUDE_DIR ${FAIRROOTPATH}/${CMAKE_INSTALL_INCLUDEDIR})
endif()
if(NOT FAIRROOT_LIBRARY_DIR)
  set(FAIRROOT_LIBRARY_DIR ${FAIRROOTPATH}/${CMAKE_INSTALL_LIBDIR})
endif()
list(PREPEND CMAKE_MODULE_PATH "${FAIRROOT_CMAKE_MODULES_DIR}")
message(STATUS "FairExamples building against FairRoot at: ${FAIRROOTPATH}")

# FairRoot's imported targets reference these packages in their link interface.
# The FairRoot config does not auto-find them, so the consumer must. Anything not
# listed above (ROOT / Boost / VMC / FairMQ / physics tools) is resolved here.
find_package2(PUBLIC FairLogger REQUIRED)
find_package2(PUBLIC yaml-cpp)
# Use the Protobuf CONFIG package (not CMake's FindProtobuf module) so that the
# imported target carries its abseil link interface. Modern Protobuf (>= 4.22)
# is built against abseil; make sure abseil is available.
find_package(absl CONFIG)
find_package2(PUBLIC Protobuf CONFIG)
if(NOT Protobuf_FOUND)
  unset(Protobuf_FOUND CACHE)
  find_package2(PUBLIC Protobuf)
endif()
find_package2(PUBLIC Flatbuffers)
find_package2(PUBLIC HEPMC)
find_package2(PUBLIC GSL)
find_package(Threads REQUIRED)

# Reuse the same build helper CMake modules the framework itself uses in-tree.
include(FairMacros)
include(ROOTMacros)
include(FairRootTargetRootDictionary)
include(WriteConfigFile)
include(CheckCompiler)

# ROOT is mandatory and must match the one FairRoot was built against
find_package2(PUBLIC ROOT REQUIRED)
Check_Compiler()
fairroot_check_root_cxxstd_compatibility()

# Make sure ROOT_LIBRARY_DIR is defined (used by dictionary generation and by
# the generated root macro test scripts)
if(NOT DEFINED ROOT_LIBRARY_DIR AND TARGET ROOT::Core)
  get_target_property(_root_core_file ROOT::Core LOCATION)
  if(_root_core_file)
    get_filename_component(ROOT_LIBRARY_DIR "${_root_core_file}" DIRECTORY)
  endif()
endif()

# VMC library, same selection as in FairRoot
if(ROOT_vmc_FOUND)
  set(VMCLIB ROOT::VMC)
else()
  find_package2(PUBLIC VMC REQUIRED)
  set(VMCLIB VMCLibrary)
endif()

# ---------------------------------------------------------------------------
# Optional / conditional dependencies used by the individual examples.
# Everything is looked up through the same find_package2 mechanism FairRoot
# itself uses, so the same `*_FOUND` / target names become available.
# ---------------------------------------------------------------------------
find_package2(PUBLIC Geant3)
find_package2(PUBLIC Geant4)
find_package2(PUBLIC Pythia6)
find_package2(PUBLIC Pythia8)
find_package2(PUBLIC VGM)
find_package2(PUBLIC Geant4VMC)
find_package2(PUBLIC FairMQ)
# fmt is a dependency of the geo check helpers used by the example unit tests
find_package2(PUBLIC fmt REQUIRED)

if(NOT DEFINED Boost_NO_SYSTEM_PATHS)
  set(Boost_NO_SYSTEM_PATHS TRUE)
endif()
if(Boost_NO_BOOST_CMAKE)
  unset(Boost_INCLUDE_DIR CACHE)
  unset(Boost_LIBRARY_DIRS CACHE)
endif()
find_package2(PUBLIC Boost
  VERSION 1.67
  COMPONENTS program_options serialization filesystem
  REQUIRED
)

if(Boost_FOUND)
  set(Boost_Avail 1)
else()
  set(Boost_Avail 0)
endif()

# Derive the FairRoot build options from the actually available (imported)
# targets, so the examples' `if(BUILD_ONLINE)` / `if(BUILD_MBS)` guards keep
# working when consumed out-of-the-tree.
if(TARGET FairRoot::Online)
  set(BUILD_ONLINE ON)
else()
  set(BUILD_ONLINE OFF)
endif()
if(TARGET FairRoot::MbsAPI)
  set(BUILD_MBS ON)
else()
  set(BUILD_MBS OFF)
endif()

# ---------------------------------------------------------------------------
# Install layout. Kept identical to FairRoot so the installed examples data
# ends up under `<prefix>/share/fairbase/examples`.
# ---------------------------------------------------------------------------
set(PROJECT_INSTALL_LIBDIR ${CMAKE_INSTALL_LIBDIR})
set(PROJECT_INSTALL_DATADIR ${CMAKE_INSTALL_DATADIR}/fairbase)

set(PROJECT_LIBRARY_PROPERTIES ${PROJECT_LIBRARY_PROPERTIES}
  VERSION "${PROJECT_VERSION}"
)

# NOTE: only redirect libraries (as FairRoot does in-tree). Executables must stay
# in their per-example CMAKE_CURRENT_BINARY_DIR, because the MQ test scripts run
# them by relative path from that directory.
set(LIBRARY_OUTPUT_PATH "${CMAKE_BINARY_DIR}/lib")

# ---------------------------------------------------------------------------
# Runtime environment for the generated root macro test scripts and for the
# dictionary generation. Mirrors what FairRoot sets in-tree.
# ---------------------------------------------------------------------------
# Working directory of the (source) examples, used by the macros at runtime.
set(VMCWORKDIR ${CMAKE_SOURCE_DIR}/examples)

# Include path exposed to the ROOT interpreter / macros
set(ROOT_INCLUDE_PATH ${FAIRROOT_INCLUDE_DIR} ${ROOT_INCLUDE_DIRS})

# Library search path for the generated test / dictionary scripts
set(LD_LIBRARY_PATH
  ${CMAKE_BINARY_DIR}/lib
  ${FAIRROOT_LIBRARY_DIR}
  ${ROOT_LIBRARY_DIR}
  ${Geant3_LIBRARY_DIR}
  ${PYTHIA6_LIBRARY_DIR}
  ${Geant4VMC_LIBRARY_DIR}
)
list(REMOVE_DUPLICATES LD_LIBRARY_PATH)

# ---------------------------------------------------------------------------
# Testing. The example geometry unit tests use Catch2 (same major version as
# FairRoot). Prefer a system provided Catch2, otherwise fetch a pinned one.
# ---------------------------------------------------------------------------
if(BUILD_TESTING)
  find_package(Catch2 3 QUIET CONFIG)
  if(NOT Catch2_FOUND)
    include(FetchContent)
    if(CMAKE_VERSION VERSION_GREATER_EQUAL 3.25)
      set(_declare_with_system SYSTEM)
    else()
      set(_declare_with_system "")
    endif()
    FetchContent_Declare(
      Catch2
      GIT_REPOSITORY https://github.com/catchorg/Catch2.git
      GIT_TAG v3.5.4
      ${_declare_with_system}
    )
    FetchContent_MakeAvailable(Catch2)
    set(_catch_module_dir ${catch2_SOURCE_DIR}/extras)
  else()
    # When found via find_package the `Catch` module is installed next to the
    # package configuration.
    set(_catch_module_dir ${Catch2_DIR})
  endif()
  list(PREPEND CMAKE_MODULE_PATH "${_catch_module_dir}")
  include(Catch)
endif()

# ---------------------------------------------------------------------------
# FairRoot tools needed by the tests.
#
# When built in-tree, FairRoot places its `parmq-server` executable in the
# build `bin/` directory and the MQ test scripts invoke it from there. Out-of
# the tree it is an installed binary, so expose it at the same location.
# ---------------------------------------------------------------------------
file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
if(EXISTS "${FAIRROOTPATH}/bin/parmq-server"
   AND NOT EXISTS "${CMAKE_BINARY_DIR}/bin/parmq-server")
  execute_process(COMMAND ${CMAKE_COMMAND} -E create_symlink
    "${FAIRROOTPATH}/bin/parmq-server" "${CMAKE_BINARY_DIR}/bin/parmq-server")
endif()

# ---------------------------------------------------------------------------
# Options
# ---------------------------------------------------------------------------
option(ENABLE_GEANT3_TESTING "Enable tests utilizing Geant3" OFF)

# ---------------------------------------------------------------------------
# Sub projects
# ---------------------------------------------------------------------------
add_subdirectory(examples)

if(BUILD_TESTING)
  include(FairExamplesTestMacros)
  add_subdirectory(tests)
endif()

add_subdirectory(templates)

# ---------------------------------------------------------------------------
# Generate a small configuration script that sets VMCWORKDIR and FAIRLIBDIR and
# sources the FairRoot configuration (which already sets up ROOT, FairLogger,
# ...). It is generated for the build tree (used by the ctest scripts) and for
# the install prefix (installed as FairExamplesConfig.{sh,csh}).
# ---------------------------------------------------------------------------
# Build tree: point at the source examples and the built libraries so the tests
# can run the examples straight out of the build directory.
set(FAIR_EXAMPLES_PREFIX ${CMAKE_BINARY_DIR})
set(VMCWORKDIR ${CMAKE_SOURCE_DIR}/examples)
set(FAIRLIBDIR ${CMAKE_BINARY_DIR}/lib)
configure_file(cmake/config.sh.in ${CMAKE_BINARY_DIR}/config.sh @ONLY)
configure_file(cmake/config.csh.in ${CMAKE_BINARY_DIR}/config.csh @ONLY)

# Install prefix
set(FAIR_EXAMPLES_PREFIX ${CMAKE_INSTALL_PREFIX})
set(VMCWORKDIR ${CMAKE_INSTALL_PREFIX}/${PROJECT_INSTALL_DATADIR}/examples)
set(FAIRLIBDIR ${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR})
configure_file(cmake/config.sh.in ${CMAKE_BINARY_DIR}/config_install.sh @ONLY)
configure_file(cmake/config.csh.in ${CMAKE_BINARY_DIR}/config_install.csh @ONLY)
install(FILES ${CMAKE_BINARY_DIR}/config_install.sh DESTINATION ${CMAKE_INSTALL_BINDIR} RENAME FairExamplesConfig.sh)
install(FILES ${CMAKE_BINARY_DIR}/config_install.csh DESTINATION ${CMAKE_INSTALL_BINDIR} RENAME FairExamplesConfig.csh)

# Summary ###################################################################
fair_summary_global_cxx_flags_standard()
fair_summary_build_types()
fair_summary_package_dependencies()
