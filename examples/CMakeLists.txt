build_lib_example(
    NAME broadcastMAC_example 
    SOURCE_FILES broadcastMAC_example.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME floodtest
    SOURCE_FILES floodtest.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME GOAL_string
    SOURCE_FILES GOAL_string.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME ddos
    SOURCE_FILES ddos.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)


build_lib_example(
    NAME ND_example
    SOURCE_FILES named_data_example.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME VBF
    SOURCE_FILES VBF.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME FloodingMac
    SOURCE_FILES floodMac.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME LibraGridTest
    SOURCE_FILES libra_grid_test.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME AlohaGridTest
    SOURCE_FILES aloha_grid_test.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME SfamaGridTest
    SOURCE_FILES sfama_grid_test.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME TrumacTest
    SOURCE_FILES trumac_test.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)

build_lib_example(
    NAME JmacTest
    SOURCE_FILES jmac_test.cc
    LIBRARIES_TO_LINK ${libnetwork}
                      ${libenergy}
                      ${libmobility}
                      ${libapplications}
                      ${libaqua-sim-ng}
)
