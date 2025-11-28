# Automatically collect source and header files in this module
# Note: file(GLOB ...) returns absolute paths. We normalize them back
# to paths relative to this directory so that ns-3's header generator
# and include wrappers get sane paths.
file(GLOB AQUA_SIM_NG_MODEL_SOURCES_ABS
    "${CMAKE_CURRENT_SOURCE_DIR}/model/*.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/model/ndn/*.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/model/lib/*.cpp"
)
file(GLOB AQUA_SIM_NG_HELPER_SOURCES_ABS
    "${CMAKE_CURRENT_SOURCE_DIR}/helper/*.cc"
)

set(AQUA_SIM_NG_SOURCES)
foreach(f ${AQUA_SIM_NG_MODEL_SOURCES_ABS} ${AQUA_SIM_NG_HELPER_SOURCES_ABS})
  file(RELATIVE_PATH rel "${CMAKE_CURRENT_SOURCE_DIR}" "${f}")
  list(APPEND AQUA_SIM_NG_SOURCES "${rel}")
endforeach()

file(GLOB AQUA_SIM_NG_MODEL_HEADERS_ABS
    "${CMAKE_CURRENT_SOURCE_DIR}/model/*.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/model/ndn/*.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/model/lib/*.h"
)
file(GLOB AQUA_SIM_NG_HELPER_HEADERS_ABS
    "${CMAKE_CURRENT_SOURCE_DIR}/helper/*.h"
)

set(AQUA_SIM_NG_HEADERS)
foreach(f ${AQUA_SIM_NG_MODEL_HEADERS_ABS} ${AQUA_SIM_NG_HELPER_HEADERS_ABS})
  file(RELATIVE_PATH rel "${CMAKE_CURRENT_SOURCE_DIR}" "${f}")
  list(APPEND AQUA_SIM_NG_HEADERS "${rel}")
endforeach()
build_lib(
    LIBNAME aqua-sim-ng
    SOURCE_FILES
        ${AQUA_SIM_NG_SOURCES}
    HEADER_FILES
        ${AQUA_SIM_NG_HEADERS}
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
#    TEST_SOURCES test/aqua-sim-test-suite.cc
)