################################################################################
#   Copyright (C) 2024 GSI Helmholtzzentrum fuer Schwerionenforschung GmbH     #
#                                                                              #
#              This software is distributed under the terms of the             #
#              GNU Lesser General Public Licence (LGPL) version 3,             #
#                  copied verbatim in the file "LICENSE"                       #
################################################################################

# Shared check helpers for the example geometry unit tests.
#
# This mirrors the `GeoBase_checks` interface target that FairRoot defines in
# its own tests/geobase. The check header (tests/geobase/checks_FairGeoSet.h) is
# vendored here so the examples can be tested out-of-the-tree against an
# installed FairRoot.
if(NOT TARGET GeoBase_checks)
  add_library(GeoBase_checks INTERFACE)
  target_link_libraries(GeoBase_checks INTERFACE
    FairRoot::GeoBase
    Catch2::Catch2
    fmt::fmt
    Boost::filesystem
  )
  target_include_directories(GeoBase_checks INTERFACE ${CMAKE_SOURCE_DIR})
  fairroot_library_settings(GeoBase_checks)
endif()

if(TARGET FairRoot::ExSimulation1)
  add_subdirectory(simulation/Tutorial1)
endif()
if(TARGET FairRoot::ExSimulation2)
  add_subdirectory(simulation/Tutorial2)
endif()
if(TARGET FairRoot::ExSimulation4)
  add_subdirectory(simulation/Tutorial4)
endif()
if(TARGET FairRoot::ExRutherford)
  add_subdirectory(simulation/rutherford)
endif()

if(TARGET FairRoot::ExTestDetector)
  add_subdirectory(advanced/Tutorial3)
endif()
if(TARGET FairRoot::ExPropagator)
  add_subdirectory(advanced/propagator)
endif()

if(TARGET FairRoot::ExPixel)
  add_subdirectory(MQ/pixelDetector)
endif()
